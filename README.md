# SEDI Implementation Guide

version 0.1.0  2026/12/17

The SEDI (State Endorsed Digital Identity) Implementation Guide is the deliverable of the SEDI program. It gives SEDI implementers what they need to understand the SEDI credential model, the KERI infrastructure that makes it work, and how to deploy that infrastructure on hosts of their choosing.

The guide is a collection of documents in this repository. Each part stands on its own, but they are written to be read together and cross-reference one another.

## Parts

| Part | Document | What it covers | Primary audience |
|------|----------|----------------|------------------|
| 1 | [SEDI Credentials and Exchange](sedi_guide.md) | KERI / CESR / ACDC / IPEX foundations; perpetual identity; root-of-trust and chain-of-authority; identity assurance; graduated disclosure; the SEDI ACDC schemas; bulk updates with SITs and a master registry; IPEX issuance and presentation examples | State agencies and agents, architects, wallet and verifier developers |
| 2 | [KERI Infrastructure Stack](keri_stack_guide.md) | Core KERI concepts, client roles, each infrastructure service (witness, watcher, mailbox, registrar, observer, boot), the bulk publish path (create events, `stageBulk`, anchor, `finalizeBulk`), observer sync of `publishedBatches`, and how they map to SEDI workflows | Architects, platform engineers |
| 3 | [Deploying the KERI Stack](deployment_guide.md) | Host-agnostic deployment: topology and sizing, admin vs public planes (including registrar admin for issuer tooling), per-service configuration, exposure rules, bring-up order, verification, and operations | Platform and operations engineers |

| Supplement | Document | Status |
|------------|----------|--------|
| A | [Local Docker Development Stack](supplemental/docker_development.md) | **Development only.** Not part of the deployment guidance and not a production reference |

## Suggested reading paths

- **Understanding the credential model.** Part 1 from the Introduction (protocol stack through terminology) through ACDC Graduated Disclosure, then Part 2 Core Concepts and Mapping to SEDI Workflows.
- **Building a wallet, issuer, or verifier.** Part 1 in full, then Part 2 Client Roles, kf-registrar / kf-observer, and Publishing credential status through bulk updates.
- **Deploying infrastructure.** Part 2 in full, then Part 3.
- **Trying the stack on a laptop.** Part 2, then Supplement A.

## Scope and constraints

- **Host and platform agnostic.** Parts 1 through 3 do not assume an operating system, cloud provider, container runtime, orchestrator, process manager, reverse proxy, or firewall product. Where a concrete value appears (a port number, a file path, an example address), it is a default or an example, not a requirement.
- **Library support first.** The behavior described here is supported by the open-source [keripy](https://github.com/WebOfTrust/keripy) library and the [KERI Foundation](https://github.com/keri-foundation) service packages. Production applications built on those APIs (enterprise issuer back ends, verifier products, citizen wallets) are the implementer's responsibility.
- **Not a specification.** The normative references are the [KERI](https://trustoverip.github.io/kswg-keri-specification/), [CESR](https://trustoverip.github.io/kswg-cesr-specification/), and [ACDC](https://trustoverip.github.io/kswg-acdc-specification/) specifications. Where this guide and a specification disagree, the specification governs.
- **Service details live with the service.** CLI flags, HTTP contracts, and configuration reference for each service are in that service's README. This guide explains how the pieces fit and what must stay consistent between them.

## Working code

- SEDI schema generation and ACDC examples: [keripy `tests/sedi`](https://github.com/WebOfTrust/keripy/tree/main/tests/sedi)
- Service repositories: [witness-hk](https://github.com/keri-foundation/witness-hk), [watcher-hk](https://github.com/keri-foundation/watcher-hk), [kf-mailbox](https://github.com/keri-foundation/kf-mailbox), [kf-registrar](https://github.com/keri-foundation/kf-registrar), [kf-observer](https://github.com/keri-foundation/kf-observer), [kf-boot](https://github.com/keri-foundation/kf-boot)
- Reference wallet: [Locksmith](https://github.com/keri-foundation/locksmith)
