# Architecture and design decisions

## Overview

```mermaid
flowchart TD
    U[Visitors and customers] --> CF[Cloudflare DNS and Tunnel]
    CF --> P
    CF --> A
    subgraph PVE[One Proxmox VE host, 8 GB RAM]
        P[Portal container: Next.js and PostgreSQL]
        A[Apps VM: deploy agent, Docker, Caddy]
        V[Customer VMs]
        B[Nightly backup job]
    end
    A -- polls for work and reports status --> P
    P -- Proxmox API --> V
    P -- short-lived repository token --> GH[GitHub]
    B -- encrypted copy --> S[Off-site object storage]
    PVE -- health alerts --> T[Telegram]
```

The website is a static Next.js export hosted separately, so it stays up when the server is off.

## How an app deploy works

1. The customer gives a repository, branch and port. The portal validates each value and raises the app's deploy number.
2. The deploy agent polls the portal and sees the new number.
3. For a private repository the portal returns a read-only token for that repository. The agent passes it to git through the environment, so it is not written to disk, arguments or logs.
4. The agent builds an image (using the repository's Dockerfile, or one it generates), starts the container on its own network and waits for the port to answer.
5. Status and logs go back to the portal. A report for an older deploy number is ignored.
6. Caddy routes the app's subdomain to the container.

## Decisions

| Decision | Why | Cost |
| --- | --- | --- |
| LXC for our own services, KVM for customers | Containers save memory; VMs isolate untrusted tenants better | Two kinds of machine to manage |
| One Next.js app, no separate API services | Fits the memory budget and is simpler to run | Portal and API scale together |
| Agent polls instead of the portal pushing | No inbound access to the build machine | A few seconds of delay |
| Own session and password code on `node:crypto` | No auth dependency; hashed session tokens, scrypt passwords | We maintain it |
| Sell managed hosting first, rent servers when orders cover the rent, own hardware later | Proves demand before spending money | Limited capacity at the start |

## Isolation and recovery

- The apps VM and managed client VMs sit on their own networks, with internet access and no route to private address ranges.
- Portal-created VMs get firewall rules that block private ranges before their first boot.
- The first-boot hardening script sets key-only SSH and a default-deny firewall that switches itself off after five minutes unless access is confirmed, which prevents a lockout.
- A VM backup was restored to a throwaway VM and booted.
- Servers unpaid past a grace period are suspended by a daily job and stay off after a host restart.
