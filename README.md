# Homelab Docker Hardening — Least-Privilege Docker Access (Documentation)

[English](README.md) | [Español](README.es.md)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg)](https://docker.com)
[![Docker Socket Proxy](https://img.shields.io/badge/docker--socket--proxy-tecnativa-0db7ed.svg)](https://github.com/Tecnativa/docker-socket-proxy)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420.svg)](https://ubuntu.com)

**Documentation only.** This repository describes how a self-hosted Ubuntu server running ~40 Docker Compose services was hardened: who may talk to the Docker API, how containers are isolated, how services are exposed, and how secrets are kept out of Git. It contains **no upstream source code**, no real addresses, no real hostnames and no secrets. Third-party images keep their own licenses (see [Third-party software](#third-party-software)).

Companion repo: [`homelab-dns-network`](https://github.com/MihaiGabrielLaudoiu/homelab-dns-network) covers DNS and the network layout. This repo does not repeat it; it links to it where the two meet.

---

## Why

Mounting `/var/run/docker.sock` into a container is equivalent to root on the host. Many self-hosted stacks do it casually: dashboards, log viewers, update daemons, reverse proxies. The goal of this work was simple:

1. **Nothing gets the raw socket unless it truly needs it.**
2. **Anything that reads Docker state gets a read-only API view**, not write access.
3. **Every container runs with the least privilege that still works**, and the exceptions are written down.
4. **Exposure is deliberate**: LAN-only, loopback, or through an authenticated tunnel. Never "published by default".
5. **Secrets never live in Compose files or in Git.**

---

## Architecture

```mermaid
flowchart LR
    subgraph Internet
        U[Remote user]
    end
    subgraph LAN[Home LAN]
        C[Client device]
    end
    subgraph Host[Ubuntu host]
        T[cloudflared<br/>outbound tunnel]
        TS[tailscale<br/>overlay network]
        subgraph AppNet[app_network — bridge]
            DSP[docker-socket-proxy<br/>GET-only, POST=0]
            DZ[dozzle / dashboards<br/>read-only views]
            APPS[Application services]
        end
        subgraph Isolated[Per-stack networks]
            AG[agents-net]
            BR[browser-net]
        end
        WT[watchtower<br/>update daemon]
        SOCK[(/var/run/docker.sock)]
    end

    U -->|HTTPS via tunnel + auth| T --> APPS
    C -->|LAN only| APPS
    TS -.->|admin access| Host
    DZ -->|tcp, read API| DSP
    DSP -->|ro mount| SOCK
    WT -->|rw mount — documented exception| SOCK
    AG --- APPS
    BR --- APPS
```

Key properties:

- **One place** speaks to the Docker Engine API on behalf of read-only tooling: `docker-socket-proxy`.
- **Per-stack networks** (for agents, browser automation, the AI gateway) are separate from the general application network, so a compromised service cannot reach every other stack.
- **Only the tunnel** is internet-facing; everything else is LAN or overlay.

---

## Before / after

The numbers come from `docker inspect` and from comparing the Compose file before and after the change. Counts are line counts in the Compose file, not a formal audit.

| Area | Before | After | Why it matters |
|---|---|---|---|
| Docker API proxy | Ran `privileged: true` | Unprivileged, `POST=0` | A privileged proxy defeats the point of a proxy |
| Socket mounts | Multiple containers mounted the socket | Proxy only (`:ro`); one documented `rw` exception (watchtower) | Fewer holders of host-root-equivalent access |
| Proxy API surface | Not set | `CONTAINERS`, `IMAGES`, `NETWORKS`, `INFO`, `STATS` = 1; `POST` = 0 | Read-only inventory, no create/exec/delete |
| Networks | One flat application network | App network plus dedicated networks per stack | Blast radius of one compromised service is smaller |
| `no-new-privileges` | 14 occurrences in the zero-trust backup | 19 occurrences in the live file | Blocks setuid-based escalation inside the container |
| Logging | Default driver on most services | `local` driver with size limits on 9 occurrences | Disk-fill and log-leak risk reduced |
| Secrets | Env files mostly `600` | Same pattern, **7 literals still pending** in one Compose file (see below) | Secrets in Git history are permanent |
| Exposure | Non-loopback ports on many services | Still ~17 services on non-loopback addresses (pending); target is LAN-bound or tunnel-only | Direct exposure is the cheapest attack path |

---

## Changes, in plain language

### 1. The Docker API goes through a proxy

`tecnativa/docker-socket-proxy` sits in front of the socket. It is mounted read-only and exposes only the API groups that read-only tools need (containers, images, networks, stats, info). Write verbs are switched off with `POST=0`. Dashboards that only *display* container state point at the proxy over the internal network, never at the socket.

### 2. The "zero trust" fix

The Compose backups from October 2026 show the proxy running with `privileged: true`, and the zero-trust backup from earlier shows the same. The live file no longer has it. Compared with those backups, the current configuration:

- removes `privileged` from the proxy (the running container reports `Privileged=false`);
- mounts the socket read-only into the proxy and turns off write endpoints (`POST=0`);
- points read-only dashboards at the proxy instead of the socket;
- keeps watchtower on the raw socket, because it must recreate containers. This is a **known, documented exception**.

The live Compose file was last modified on 2026-11-11.

### 3. Network segmentation

- `app_network` is a plain bridge for the general stack.
- Stack-specific networks (agent gateway, headless browser, AI gateway) are `external` networks owned by their own Compose project. Services join only the network they need.
- Host networking is used only where a service needs the host's interfaces (the tunnel connector and the overlay-network client). Each use is a deliberate exception.

### 4. Least privilege per container

Applied where the image allowed it:

- `security_opt: [no-new-privileges:true]`
- explicit `user: <uid>:<gid>` for services that run unprivileged images
- `restart: unless-stopped` plus healthchecks on stateful services
- `logging` with a bounded driver

Still open: `cap_drop: [ALL]` and `read_only: true` are **not** applied broadly yet. Several images need writable paths or capabilities, and each one needs a tested exception list before it can be enforced.

### 5. Exposure policy (target)

- Admin UIs should bind to a loopback or LAN address rather than all interfaces.
- Public access should go only through the outbound tunnel, behind an authentication layer.
- Remote administration should use the overlay network, not a forwarded port.
- Router port forwarding to Docker services is not part of the design.

Status of this target is listed under [Pending work](#pending-work-honest-status).

### 6. Host firewall visibility

Host firewall rules are managed with UFW. A small script exports the read-only UFW status into a JSON file that a local dashboard reads. It runs `ufw status` through non-interactive `sudo -n`, so it never prompts and never changes rules. The rules themselves are not published here.

### 7. Secrets

- Values live in environment files with mode `600`, owned by the service user, outside any Git repository.
- Compose files reference them with `${VAR}` and never hold the values.
- Backups of Compose files are kept, but they are local only and are not committed.
- A secret that was ever committed is treated as compromised and rotated, not just deleted.

---

## Hardening checklist (reusable)

Copy this into your own repo and tick it per service.

**Docker API**
- [ ] No container mounts `/var/run/docker.sock` unless it is listed in the exceptions file
- [ ] Read-only consumers use a socket proxy with `POST=0`
- [ ] The proxy itself is not `privileged`
- [ ] The proxy is reachable only from the networks that need it

**Container runtime**
- [ ] `security_opt: [no-new-privileges:true]`
- [ ] Non-root `user:` where the image supports it
- [ ] `cap_drop: [ALL]` with `cap_add` only for documented needs
- [ ] `read_only: true` with `tmpfs` for scratch paths, where tested
- [ ] `mem_limit` / `pids_limit` on services that can runaway

**Network**
- [ ] One network per stack; no service on every network
- [ ] No `network_mode: host` except for the tunnel connector
- [ ] Admin UIs bound to loopback or LAN, not `0.0.0.0`
- [ ] No router port forwarding to Docker services

**Secrets**
- [ ] No literal passwords/tokens in Compose files (`grep` in CI or pre-commit)
- [ ] Env files `600`, outside the repo, listed in `.gitignore`
- [ ] Secrets rotated after any accidental commit

**Operations**
- [ ] Healthchecks on stateful services
- [ ] Log rotation configured
- [ ] Compose backup before each change, with a dated name
- [ ] Image updates reviewed (pinned tags for critical services)

---

## Stack and tools

| Component | Role |
|---|---|
| Docker Engine + Compose v2 | Runtime |
| `tecnativa/docker-socket-proxy` | Filtered, mostly read-only Docker API |
| `cloudflared` | Outbound-only tunnel for the few public routes |
| `tailscale` | Overlay access for administration |
| UFW | Host firewall (read-only status export) |
| Watchtower | Image update daemon (documented `rw` socket exception) |

---

## Files in this repo

| File | Purpose |
|---|---|
| [`docker-compose.example.yml`](docker-compose.example.yml) | Sanitized pattern: socket proxy, hardened service, per-stack network |
| [`.env.example`](.env.example) | Placeholder variables only |
| [`LICENSE`](LICENSE) | AGPL-3.0 for the documentation |

---

## Pending work (honest status)

Found during the review, not yet fixed:

- The socket proxy container itself does not yet set `cap_drop`, `no-new-privileges` or `read_only` (checked with `docker inspect`).
- Seven secret-looking literals still sit in one Compose file; they will move to environment files.
- Some environment files are not `600` yet (group/world readable).
- About 17 services still publish ports on a non-loopback address. Each needs a decision: keep on LAN, bind to loopback, or move behind the tunnel.
- Watchtower keeps a writable socket. Alternatives (scheduled manual updates, or an API-only updater) are under evaluation.

---

## Screenshots

No UI screenshots are included. Dashboards show private hostnames and addresses, and the value of this repo is in the configuration decisions, which the diagrams and tables capture without exposing the environment.

---

## Origin / configuration on this server

- The socket proxy container was created on **2026-10-20** (`docker inspect`, `Created` field). That date is the initial commit of this repo.
- The October 2026 Compose backups record the configuration before the change, and the live file was modified on 2026-11-11.
- All verification was read-only (`docker ps`, `docker inspect`, `diff`, `grep`, `stat`). No container was restarted and no config file was edited during the review.

---

## Third-party software

Docker, Docker Compose, `tecnativa/docker-socket-proxy` (MIT), cloudflared (Apache-2.0), Tailscale (client licenses vary), UFW (GPL-2.0), Watchtower (MIT) and the application images listed in the server's Compose file belong to their respective authors. **This repository does not include or redistribute their source code.** It documents configuration decisions made by the owner of this homelab.

## Disclaimer

Documentation for educational and reference purposes. Review every setting against your own threat model before reusing it. Nothing here is a substitute for a security audit.

## License

Documentation: [AGPL-3.0](LICENSE).
