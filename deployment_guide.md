# SEDI Implementation Guide — Part 3: Deploying the KERI Stack

version 0.1.0  2026/12/17

This is Part 3 of the [SEDI Implementation Guide](README.md). It assumes familiarity with the services and planes described in [Part 2: KERI Infrastructure Stack](keri_stack_guide.md).

## Introduction

This part explains how to deploy the KERI stack for SEDI on infrastructure of your choosing. It is deliberately host and platform agnostic: it states what each service needs, what must be reachable from where, and what must stay consistent between services, but it does not prescribe an operating system, cloud provider, container runtime, orchestrator, process manager, reverse proxy, or firewall product.

Concrete values in this part (ports, paths, example hostnames) are defaults or examples. Substitute your own as long as the consistency rules in [Network Planes and URL Consistency](#network-planes-and-url-consistency) hold.

What you supply:

| Capability | Requirement |
|------------|-------------|
| **Hosts** | Machines, VMs, or containers that can run long-lived Python processes with persistent local storage |
| **Process supervision** | Restart on failure, start ordering, environment injection, raised file-descriptor limits, log capture |
| **TLS termination** | In front of `kf-boot` at minimum, and in front of any other public surface you serve over HTTPS |
| **Network policy** | The ability to restrict boot and admin ports to specific sources while exposing public ports to clients |
| **Secret storage** | A place to keep keystore passcodes outside of scripts and configuration files |
| **Backups** | Durable copies of each service's data directories |

For a local, single-machine stack to experiment with, see [Supplement A: Local Docker Development Stack](supplemental/docker_development.md). That supplement is for development only and is not a deployment reference.

## Prerequisites

Every host that runs a stack service needs:

- **Python 3.14** and a virtual environment per service. The examples use [uv](https://docs.astral.sh/uv/) to manage Python versions and environments; any equivalent tool works.
- **libsodium** (the shared library and headers) for keripy's cryptography.
- A C build toolchain and Git, because packages are installed from source.

The service packages are not yet published to PyPI. Install `keri` from the keripy repository first, then the service package, into the same environment:

```bash
uv venv --python 3.14 venv
. venv/bin/activate
uv pip install "keri @ git+https://github.com/WebOfTrust/keripy.git"
uv pip install git+https://github.com/keri-foundation/witness-hk.git
```

| Service | Package source |
|---------|----------------|
| `witopnet` | `git+https://github.com/keri-foundation/witness-hk.git` |
| `watopnet` | `git+https://github.com/keri-foundation/watcher-hk.git` |
| `kf-mailbox` | `git+https://github.com/keri-foundation/kf-mailbox.git` |
| `kf-registrar` | `git+https://github.com/keri-foundation/kf-registrar.git` (install with `UV_NO_SOURCES=1`) |
| `kf-observer` | `git+https://github.com/keri-foundation/kf-observer.git` (install with `UV_NO_SOURCES=1`) |
| `kf-boot` | `git+https://github.com/keri-foundation/kf-boot.git` |

`UV_NO_SOURCES=1` tells uv to ignore the package's development source override, which points at a local keripy checkout, so the Git install of `keri` is used. Pin each package to a tag or commit for reproducible deployments.

Run every service as an unprivileged, dedicated user. None of them need elevated privileges.

## Topology and Sizing

### Recommended counts

These are practical defaults for an operational pool, not protocol minimums. Adjust for load and threat model.

| Service | Recommended count | Notes |
|---------|-------------------|-------|
| `witopnet` | **4** | Four witness backends let `kf-boot` offer a `3-of-4` witness threshold. Place each in a separate failure domain |
| `watopnet` | **At least 1**; one per witness host is common | `kf-boot` allocates against a single configured watcher backend. Others are useful as independent watchers for relying parties |
| `kf-mailbox` | **1** | Scale out if store-and-forward volume demands it |
| `kf-registrar` | **1 per issuer deployment** | Serves both bulk-updated and ordinary registries. Run as a single process per issuer: a bulk batch is staged and finalized in the same process. Admin plane is issuer-tooling-facing; public plane is observer-facing, never wallet status |
| `kf-observer` | **1 or more** | Client-facing for status and SIT proofs. Add instances for capacity or geographic proximity; each syncs `publishedBatches` independently |
| `kf-boot` | **1 per pool** | Single onboarding and account authority, behind TLS |

### Who operates what

SEDI separates responsibilities, and the deployment should reflect that:

- **Witnesses and watchers** may be operated by the State, by a hosting provider on its behalf, or by independent operators. Issuers (the Root AID, Organizational Units, Issuing Agents) designate their own witnesses.
- The **registrar** is operated by or for an **issuer**. It holds the issuer's Hab keys, its private unpublished registry state, and the SITs it builds (`stageBulk`), and it signs publication replies and anchors seals in the issuer's KEL. It therefore belongs inside the issuer's trust boundary and should be protected like the issuer's signing environment. Issuer operators and tooling (Locksmith or equivalent) reach it through the admin plane.
- **Observers** are operated by or for **verifiers** and the wider ecosystem. They need only the registrar's public URL and witness access, and need not share an operator, network, or host with the registrar. Independent operation is what makes observers an effective privacy barrier between verifiers and issuers.
- **kf-boot** and **kf-mailbox** belong to whoever offers hosted onboarding to wallets.

### Reference layout: four failure domains

A balanced layout runs one witness and one watcher in each of four failure domains, plus one additional service per domain:

| Failure domain | Always | Plus |
|----------------|--------|------|
| 1 | `witopnet`, `watopnet` | `kf-boot` and its TLS terminator |
| 2 | `witopnet`, `watopnet` | `kf-registrar` |
| 3 | `witopnet`, `watopnet` | `kf-observer` |
| 4 | `witopnet`, `watopnet` | `kf-mailbox` |

No service requires co-location with another. `kf-boot` only needs to reach the boot surfaces of the witnesses, watcher, and mailbox it allocates; the observer only needs the registrar's public surface and witnesses. A production SEDI deployment would typically move the registrar into the issuer's environment and run observers under separate operators, as described above. The examples in the rest of this part use hostnames `h1.example.net` through `h4.example.net` for the four domains.

## Network Planes and URL Consistency

This section contains the most important consistency rules in the deployment. Most integration failures come from violating them.

### Boot URL versus public URL

| Kind | Used by | Configured as |
|------|---------|---------------|
| **Boot** | `kf-boot` calling witness, watcher, and mailbox management APIs | Witness and watcher `--boothost` / `--bootport`; mailbox `--boot-host` / `--boot-port`; `boot_url` entries in `kf-boot` configuration |
| **Admin** | Issuer tooling and operators calling registrar create-event / `privateHead` / `stageBulk` / `bulkStatus` / `finalizeBulk` | Registrar `--boothost` / `--bootport` |
| **Public** | Wallets, verifiers, observers, and allocation payloads | `curls` in each service's KERI configuration; mailbox `--public-url`; `public_url` entries in `kf-boot` configuration |

Rules:

1. Each witness `public_url` given to `kf-boot` must equal `witopnet.curls[0]` in that witness's configuration (the same string; be consistent about trailing slashes).
2. The watcher public URL given to `kf-boot` must equal `watopnet.curls[0]` in that watcher's configuration.
3. The mailbox public URL wallets receive comes from the mailbox's own `--public-url`, not from `kf-boot`. It must be reachable by clients.
4. Boot and public URLs need not share a hostname. **Boot** must be reachable from `kf-boot`. **Admin** must be reachable from issuer tooling. **Public** must be reachable from clients (and from observers for the registrar).
5. Bind public HTTP listeners to an interface clients can reach. Bind boot and admin listeners to an operator-only interface or restrict them with network policy.
6. If you serve a public surface over HTTPS, put the `https://` URL in `curls` and in the matching `kf-boot` `public_url`, and terminate TLS in front of that listener. Change both together.

Keep the bind address and the advertised URL as separate settings even when they look the same. They diverge as soon as clients reach a service through NAT, a load balancer, a CDN, or published container ports.

### Default ports and exposure

| Service | Surface | Default port | Must be reachable from |
|---------|---------|--------------|------------------------|
| `witopnet` | Boot | 5631 | `kf-boot` only |
| `witopnet` | Public | 5632 | Wallets, verifiers, observers |
| `watopnet` | Boot | 7631 | `kf-boot` only |
| `watopnet` | Public | 7632 | Wallets, verifiers |
| `kf-mailbox` | Boot | 6731 | `kf-boot` only |
| `kf-mailbox` | Public | 6732 | Wallets, verifiers |
| `kf-registrar` | Admin | 6631 | Issuer tooling and operators only |
| `kf-registrar` | Public | 6632 | Observers syncing `publishedBatches` (and operator tooling) |
| `kf-observer` | Public | 6633 | Verifiers and wallets |
| `kf-boot` | HTTP | 9723 | The local TLS terminator only; clients reach it through HTTPS |

Ports are configurable. Never expose boot or admin ports to the public internet. Tighten public ports to known client networks when you can.

## Service Configuration

Each KERI service reads a JSON configuration file from `<config-dir>/keri/cf/`. `--config-dir` names the directory **above** `keri/cf/`. The `dt` fields are configuration timestamps; any valid ISO-8601 datetime works. The examples use shell-style placeholders such as `${PUBLIC_WITNESS_URL}` for values you substitute per host.

Many operators write the configuration file from environment variables in a small launch script immediately before starting the process. That keeps advertised URLs in one place and makes per-host differences explicit.

Set `KERI_BASER_MAP_SIZE` (bytes) in each service's environment to size the LMDB map; `2147483648` (2 GiB) is a reasonable starting value.

### Witness (`witopnet`)

Configuration file `<config-dir>/keri/cf/main/witopnet.json`:

```json
{
  "dt": "2026-01-01T00:00:00.000000+00:00",
  "witopnet": {
    "dt": "2026-01-01T00:00:00.000000+00:00",
    "curls": ["${PUBLIC_WITNESS_URL}/"]
  }
}
```

Start:

```bash
witopnet marshal start \
  --config-dir "${WITNESS_CONFIG_DIR}" \
  --base witopnet \
  --host 0.0.0.0 \
  --http 5632 \
  --boothost "${OPERATOR_ADDRESS}" \
  --bootport 5631
```

One `witopnet` process hosts many witness identities that `kf-boot` provisions. Run one process per failure domain; use a distinct `--base` if you run more than one on the same storage. Persistent state lives under the configuration directory.

### Watcher (`watopnet`)

Configuration file `<config-dir>/keri/cf/main/watopnet.json`:

```json
{
  "dt": "2026-01-01T00:00:00.000000+00:00",
  "watopnet": {
    "dt": "2026-01-01T00:00:00.000000+00:00",
    "curls": ["${PUBLIC_WATCHER_URL}/"]
  }
}
```

Start:

```bash
watopnet start \
  --config-dir "${WATCHER_CONFIG_DIR}" \
  --host 0.0.0.0 \
  --http 7632 \
  --boothost "${OPERATOR_ADDRESS}" \
  --bootport 7631
```

### Mailbox (`kf-mailbox`)

The mailbox takes its settings on the command line:

```bash
kf-mailbox serve \
  --boot-host "${OPERATOR_ADDRESS}" \
  --boot-port 6731 \
  --host 0.0.0.0 \
  --port 6732 \
  --base mailbox \
  --public-url "${PUBLIC_MAILBOX_URL}"
```

The mailbox stores its data under the service user's home directory; give that user a dedicated, backed-up home.

### Registrar (`kf-registrar`)

Configuration file `<config-dir>/keri/cf/kf-registrar.json`:

```json
{
  "dt": "2026-01-01T00:00:00.000000+00:00",
  "kf-registrar": {
    "dt": "2026-01-01T00:00:00.000000+00:00",
    "curls": ["${PUBLIC_REGISTRAR_URL}/"]
  }
}
```

Start:

```bash
kf-registrar start \
  --name registrar \
  --alias registrar \
  --base registrar \
  --config-dir "${REGISTRAR_CONFIG_DIR}" \
  --config-file kf-registrar \
  --host 0.0.0.0 \
  --http 6632 \
  --boothost "${ADMIN_ADDRESS}" \
  --bootport 6631 \
  --passcode "${KERI_PASSCODE}" \
  --no-prompt
```

The registrar has its own keystore. `--passcode` takes a long-lived 22-character passcode (bran) so `--no-prompt` can reopen the same keystore after a restart. Generate it once, keep it in your secret store, and inject it as `KERI_PASSCODE` through the process supervisor. Do not write it into scripts or configuration files. Some operators format the bran with hyphens for readability; strip them before passing it.

The admin listener (`--boothost` / `--bootport`) is the issuer-tooling plane: create registries, create unpublished child TEL events, `privateHead`, `stageBulk`, the anchor of the returned seal, `bulkStatus`, and `finalizeBulk`. The public listener (`--host` / `--http`, advertised in `curls`) serves `publishedBatches`, `publishedBulk`, and `publishedTel` only. Unpublished tips must never appear on the public plane. The registrar's keystore holds the issuer Hab that anchors seals in the issuer's KEL and signs publication replies, so back up and guard it as the issuer's signing keys (see [Operations](#operations)).

Run one registrar process per issuer. A bulk batch is staged and finalized in the same process; pending batches and publication records are held in memory, so a restart discards a pending batch (the issuer restages) and does not restore previously published batch records. Committed SIT nodes and leaves and accepted TEL events are in LMDB. See [Part 2: Publishing credential status through bulk updates](keri_stack_guide.md#publishing-credential-status-through-bulk-updates).

### Observer (`kf-observer`)

Configuration file `<config-dir>/keri/cf/kf-observer.json`:

```json
{
  "dt": "2026-01-01T00:00:00.000000+00:00",
  "kf-observer": {
    "dt": "2026-01-01T00:00:00.000000+00:00",
    "curls": ["${PUBLIC_OBSERVER_URL}/"],
    "registrars": ["${REGISTRAR_PUBLIC_URL}/"],
    "witnesses": ["${WITNESS_PUBLIC_URL}/"]
  },
  "kram": {
    "enabled": true,
    "denials": [],
    "caches": {
      "~": [1000, 5000, 60000, 300000, 5000, 60000, 300000]
    }
  }
}
```

`registrars` lists the public URLs of the registrars this observer syncs from (public plane only—never the admin port). Sync uses `publishedBatches` as the unit of work, then member TELs and proofs as needed. `witnesses` lists witness public URLs used to fetch issuer KELs for anchor verification. The `kram` block configures KRAM timeliness windows for signed queries; see the kf-observer README before changing it.

Start:

```bash
kf-observer start \
  --name observer \
  --alias observer \
  --base observer \
  --config-dir "${OBSERVER_CONFIG_DIR}" \
  --config-file kf-observer \
  --host 0.0.0.0 \
  --http 6633 \
  --registrar "${REGISTRAR_PUBLIC_URL}/" \
  --witness "${WITNESS_PUBLIC_URL}/" \
  --passcode "${KERI_PASSCODE}" \
  --no-prompt
```

The observer has its own keystore and passcode, handled the same way as the registrar's. No introduction, OOBI exchange, or allow-listing between observer and registrar is required. Verifier queries are served from the local verified cache and `sitProofs`; they never call the registrar admin plane.

### Boot (`kf-boot`)

`kf-boot` is configured through environment variables:

| Variable | Meaning | Example |
|----------|---------|---------|
| `KF_BOOT_HOST` | Bind address; keep on loopback behind the TLS terminator | `127.0.0.1` |
| `KF_BOOT_PORT` | Bind port | `9723` |
| `KF_BOOT_DB_PATH` | Account and session database directory | `/srv/keri/kfboot/var` |
| `KF_BOOT_KERI_DIR` | Boot server keystore directory | `/srv/keri/kfboot/keri` |
| `KF_BOOT_WITNESS_BACKENDS` | Comma-separated `id\|boot_url\|public_url` entries, one per witness backend | see below |
| `KF_BOOT_WAT_BOOT_URL` | Watcher boot URL used for allocation | `http://h1.example.net:7631` |
| `KF_BOOT_WAT_PUBLIC_URL` | Matching watcher public URL; must equal that watcher's `curls[0]` | `http://h1.example.net:7632` |
| `KF_BOOT_MBX_BOOT_URL` | Mailbox boot URL. Setting it enables mailbox allocation | `http://h4.example.net:6731` |
| `KF_BOOT_ONBOARDING_PUBLIC_URL` | Public onboarding URL clients use | `https://boot.example.net/onboarding` |
| `KF_BOOT_ACCOUNT_PUBLIC_URL` | Public account URL clients use | `https://boot.example.net/account` |

Example witness backends for the four-domain layout:

```text
KF_BOOT_WITNESS_BACKENDS=wit-1|http://h1.example.net:5631|http://h1.example.net:5632,wit-2|http://h2.example.net:5631|http://h2.example.net:5632,wit-3|http://h3.example.net:5631|http://h3.example.net:5632,wit-4|http://h4.example.net:5631|http://h4.example.net:5632
```

Use `KF_BOOT_WITNESS_BACKENDS` rather than the single-backend `KF_BOOT_WIT_BOOT_URL` and `KF_BOOT_WIT_PUBLIC_URL` variables. With at least four backends, `kf-boot` offers the `3-of-4` profile. Start the service with `kf-boot`.

## Platform Requirements

### Process supervision

Whatever supervises the services must:

- Restart a service when it exits unexpectedly.
- Start witnesses before watchers on the same host, and honor the cross-host order in [Bring-up Order](#bring-up-order).
- Inject secrets such as `KERI_PASSCODE` from the secret store into the service environment.
- Raise the open-file limit to at least **65536** for every service. The common default of about 1024 is exhausted at roughly 100 hosted witness identities per `witopnet`.
- Capture and rotate logs.
- Run each service as the dedicated unprivileged user.

### TLS and reverse proxy for `kf-boot`

`kf-boot` listens on loopback; clients reach it over HTTPS through a TLS terminator on the same host. The terminator must:

- Forward `/health`, `/bootstrap/config`, `/onboarding` (and everything under it), and `/account` (and everything under it) to the `kf-boot` upstream.
- Return 404 for any other path, unless you deliberately merge other content into the same virtual host.
- Allow request bodies of at least 64 MB and read and send timeouts of at least 300 seconds on `/onboarding` and `/account`, because allocation can be slow.
- Pass the usual forwarding headers (`Host`, `X-Forwarded-For`, `X-Forwarded-Proto`).

The public URLs in `KF_BOOT_ONBOARDING_PUBLIC_URL` and `KF_BOOT_ACCOUNT_PUBLIC_URL` must match the HTTPS names the terminator serves.

### Network policy

Apply the exposure rules from [Default ports and exposure](#default-ports-and-exposure). In particular:

- Admit witness, watcher, and mailbox boot ports only from the `kf-boot` host, including the case where `kf-boot` shares a host with them.
- Admit the registrar admin port only from issuer tooling host(s) and operators.
- Do not expose the `kf-boot` port directly; expose only the TLS terminator.

## Bring-up Order

1. **Witnesses (`witopnet`)** in every failure domain, with correct `curls`.
2. **Watchers (`watopnet`)**, after the witnesses on the same host.
3. **Registrar (`kf-registrar`)**. Confirm the public surface answers and the admin surface is reachable only from the issuer tooling network.
4. **Observer (`kf-observer`)**, configured with the registrar's public URL and witness URLs. Confirm `publishedBatches` sync progresses once the issuer has published.
5. **Mailbox (`kf-mailbox`)**.
6. **Boot (`kf-boot`)** last among infrastructure services, so every witness, watcher, and mailbox boot URL it allocates against is already reachable.
7. **Clients.** Point wallets at Boot discovery, complete onboarding, and use the returned public endpoints. Point issuer tooling at the registrar admin URL for create-event / `stageBulk` / anchor / `finalizeBulk`. Point status queries at an observer, never the registrar.

```mermaid
flowchart LR
  Wit[witopnet] --> Wat[watopnet]
  Reg[kf-registrar] --> Obs[kf-observer]
  Wit --> Boot[kf-boot]
  Wat --> Boot
  Mbx[kf-mailbox] --> Boot
  Boot --> Client[Wallets]
  Obs --> Client
```

On a cold start of the four-domain layout, bring up domain 4 (mailbox), then 2 (registrar), then 3 (observer), then 1 (`kf-boot`).

## Verification

From the `kf-boot` host, after all services are up:

| Check | Request | Expect |
|-------|---------|--------|
| Witness boot (each backend) | `GET http://<witness-host>:5631/health` | A healthy response, often 204 |
| Witness public | `GET` on each witness `public_url`, from a client network | Any HTTP status (not a connection failure) |
| Watcher boot | `GET http://<watcher-host>:7631/watchers` | Any HTTP status, often 405; many builds do not define `/health` on this port |
| Mailbox boot | `GET http://<mailbox-host>:6731/health` | 200 or 204 |
| Mailbox public | `GET` on the mailbox public URL, from a client network | Any HTTP status |
| Registrar public | `GET http://<registrar-host>:6632/health` | Healthy |
| Observer | `GET http://<observer-host>:6633/health` | Healthy |
| Boot health | `GET http://127.0.0.1:9723/health` and through HTTPS | JSON with `"status": "ok"` |
| Boot discovery | `GET /bootstrap/config` | `bootstrap.account_options` includes `3-of-4` with `witness_count` 4 and `toad` 3; `bootstrap.mailbox_enabled` is true when a mailbox boot URL is configured |

End-to-end checks:

- A test onboarding allocation returns public witness, watcher, and mailbox URLs that exactly match the configured `curls` and `--public-url`.
- After issuer tooling completes create events → `stageBulk` → KEL anchor → `finalizeBulk`, the observer syncs the new `publishedBatches` entry without errors, and a signed query to the observer for a known registry returns verified registry events with SIT proofs, or the documented not-found or pending status.
- Staged (unpublished) events are invisible on the registrar public plane and absent from observer answers.
- No holder or verifier path requires contacting the registrar; only issuer tooling uses the admin plane.

Troubleshooting:

- **Connection refused on a boot URL from `kf-boot`.** The service's boot bind address is wrong, or network policy is not admitting the `kf-boot` host.
- **Wallet reports the network is unreachable for a public URL.** Clients cannot route to the address in `curls`. Fix the advertised public URL (and the matching `kf-boot` `public_url`), not the boot plane.
- **`3-of-4` is missing from bootstrap configuration.** `kf-boot` has fewer than four reachable witness backends.

## Operations

- **Backups.** Back up each service's persistent state: witness and watcher configuration directories (which contain their databases), `KF_BOOT_DB_PATH` and `KF_BOOT_KERI_DIR`, the registrar's and observer's configuration directories and keystores (including LMDB-backed TEL and SIT tree state on the registrar), and the mailbox user's home directory.
- **Passcodes.** Keep the registrar and observer passcodes in the secret store and expose them only to the service environment. Losing a passcode means the service cannot reopen its keystore unattended.
- **Logs.** Rotate or cap service logs.
- **Moving the allocation watcher.** Change `KF_BOOT_WAT_BOOT_URL` and `KF_BOOT_WAT_PUBLIC_URL` to the new watcher and restart `kf-boot`. Existing accounts keep the watcher they were given.
- **Moving the mailbox.** Change `KF_BOOT_MBX_BOOT_URL`, admit the new boot port only from `kf-boot`, and make sure the new `--public-url` is reachable by wallets.
- **Bulk-update window.** The issuer's bulk-update period is governance configuration. Close the window by calling `stageBulk` / `finalizeBulk` on a schedule that satisfies the revocation SLA in the ecosystem governance framework, and size observer refresh to match (see [Part 1](sedi_guide.md#static-perpetual-proof-of-issuance-versus-dynamic-proof-of-state)).
- **Allocation retries.** `kf-boot` allocations are designed to be retried safely. Follow the kf-boot README "State And Retry Rules" rather than cleaning up partial state by hand.

## Invariants

- Boot and admin surfaces are for `kf-boot`, issuers, and operators, never for end-user wallets.
- Advertised public URLs (`curls`, `--public-url`, and `kf-boot` `public_url` entries) must match what clients can actually reach.
- The registrar is never client-facing for status. Verifiers and holder wallets use observers.
- Only issuer tooling uses the registrar admin plane (create events, `stageBulk`, anchor, `finalizeBulk`, `privateHead`).
- The registrar holds the issuer Hab keys; treat its keystore as the issuer's signing keys.
- Only published bulk updates (`publishedBatches` / `publishedTel`) are visible on the registrar's public side.
- `kf-boot` does not stand up or configure the registrar or observer.
