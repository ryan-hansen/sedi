# SEDI Implementation Guide — Supplement A: Local Docker Development Stack

version 0.1.0  2026/12/17

> **Development only.** This supplement describes a convenience stack for developers and evaluators. It is not part of the deployment guidance in [Part 3](../deployment_guide.md), it is not a production reference, and it makes choices (default passcodes, all services on one machine, plain HTTP, admin ports published to localhost) that are unacceptable in production.

This is a supplement to the [SEDI Implementation Guide](../README.md). It assumes you have read [Part 2: KERI Infrastructure Stack](../keri_stack_guide.md).

## What it is

The [kf-boot](https://github.com/keri-foundation/kf-boot) repository includes a `docker-compose.yml` that runs the four-failure-domain reference layout from [Part 3](../deployment_guide.md#reference-layout-four-failure-domains) on a single machine. Each domain is a container:

| Container | Services |
|-----------|----------|
| `host-1` | `witopnet`, `watopnet`, `kf-boot` |
| `host-2` | `witopnet`, `watopnet`, `kf-registrar` |
| `host-3` | `witopnet`, `watopnet`, `kf-observer` |
| `host-4` | `witopnet`, `watopnet`, `kf-mailbox` |

It is useful for running a wallet such as [Locksmith](https://github.com/keri-foundation/locksmith) against a complete stack, for trying the onboarding and credential-status flows, and for developing changes to the services themselves.

## Prerequisites

- Docker with Compose v2.
- Sibling checkouts next to `kf-boot`: `keripy`, `witness-hk`, `watcher-hk`, `kf-mailbox`, `kf-registrar`, and `kf-observer`. The image installs those working trees in editable mode, and Compose bind-mounts them, so containers run your local branches. Rebuild when dependencies or packaging metadata change; ordinary code edits do not need a rebuild.

## Running it

From the `kf-boot` checkout:

```bash
docker compose up -d --build
curl -sS http://127.0.0.1:9723/health     # kf-boot
curl -sS http://127.0.0.1:6731/health     # kf-mailbox boot
curl -sS http://127.0.0.1:6632/health     # kf-registrar public
curl -sS http://127.0.0.1:6633/health     # kf-observer
docker compose logs -f host-1
docker compose down -v                    # stop and delete all state
```

Point a local wallet at `http://127.0.0.1:9723/onboarding` and `http://127.0.0.1:9723/account` for onboarding, and at `http://127.0.0.1:6633/` for observer queries.

## How it applies the boot and public planes

The stack demonstrates the [boot versus public URL rules](../deployment_guide.md#boot-url-versus-public-url) with deliberately different values for each plane:

- **Boot plane.** Containers sit on a private Docker network with fixed addresses `192.0.2.11` through `192.0.2.14`. `kf-boot` in `host-1` reaches every witness, watcher, and mailbox boot port on those addresses.
- **Public plane.** Advertised `curls` and `kf-boot` `public_url` entries use ports published on `127.0.0.1`, so a wallet running on the Docker host can open the URLs `kf-boot` returns.

| Container | Boot address | Witness public | Watcher public | Other public |
|-----------|--------------|----------------|----------------|--------------|
| `host-1` | `192.0.2.11` | `http://127.0.0.1:5632` | `http://127.0.0.1:7632` | `kf-boot` on `:9723` |
| `host-2` | `192.0.2.12` | `http://127.0.0.1:25632` | `http://127.0.0.1:27632` | `kf-registrar` on `:6632` |
| `host-3` | `192.0.2.13` | `http://127.0.0.1:35632` | `http://127.0.0.1:37632` | `kf-observer` on `:6633` |
| `host-4` | `192.0.2.14` | `http://127.0.0.1:45632` | `http://127.0.0.1:47632` | `kf-mailbox` on `:6732` |

The observer syncs from the registrar over the private network (`http://192.0.2.12:6632/`). There is no TLS terminator; `kf-boot` is published directly on port 9723.

## Mapping to Part 3 settings

The container entrypoints use the same settings described in [Part 3: Service Configuration](../deployment_guide.md#service-configuration):

| Compose environment | Part 3 setting |
|---------------------|----------------|
| `HOST_IP` | Boot bind address (`--boothost`, `--boot-host`) and boot URLs |
| `PUBLIC_WITNESS_URL`, `PUBLIC_WATCHER_URL` | Witness and watcher `curls`, and `kf-boot` `public_url` entries |
| `PUBLIC_MAILBOX_URL` | Mailbox `--public-url` |
| `PUBLIC_REGISTRAR_URL`, `PUBLIC_OBSERVER_URL` | Registrar and observer `curls` |
| `REGISTRAR_URL` | Observer `registrars` and `--registrar` |
| `KF_BOOT_*` | `kf-boot` environment variables |
| `KERI_PASSCODE` | Registrar and observer keystore passcodes |

## Differences from a real deployment

| Area | Docker development stack | Real deployment (Part 3) |
|------|--------------------------|--------------------------|
| Failure domains | One machine | Separate hosts or zones |
| Passcodes | Defaults in `docker-compose.yml`, overridable with `REGISTRAR_KERI_PASSCODE` and `OBSERVER_KERI_PASSCODE` | Generated per deployment and injected from a secret store |
| TLS | None | TLS in front of `kf-boot`, and in front of other public surfaces as required |
| Boot and admin ports | Published on localhost for convenience | Reachable only from `kf-boot`, issuer tooling, and operators |
| Packages | Editable installs from local working trees | Pinned installs from the service repositories |
| Operators | One | Registrar (which holds the issuer Hab) inside the issuer's trust boundary; issuer tooling drives admin (`stageBulk` / `finalizeBulk`); observers run independently |

When moving from Docker to real hosts, keep the same separation of settings: set the public URLs to addresses wallets can route to, the boot URLs to addresses `kf-boot` can route to, and the registrar admin URL to an address only issuer tooling can reach. Point local issuer tooling at `http://127.0.0.1:6631/` for admin calls; observers sync from `http://127.0.0.1:6632/`.
