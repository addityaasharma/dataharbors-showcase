# Data Harbors

A small self-hosted cloud for Indian businesses and developers: a customer portal, VM provisioning, deploy-from-GitHub app hosting, billing and backups, built on a single 8 GB machine.

Website: [dataharbors.in](https://dataharbors.in)

This repository contains documentation and design only. The source is in a private repository.

![Data Harbors website](docs/images/website.png)

## What it does

**Customer portal**
- Sign-up with email or GitHub, server orders, UPI payment submission and staff confirmation.
- VM creation and power control through the Proxmox API, live status, support tickets.
- Invoices with GST (when the seller is registered), consecutive numbering per Indian financial year and CSV downloads.

**App hosting**
- Deploy a website or backend from a GitHub repository, public or private.
- Build detection for Dockerfile, Node, Python and static sites.
- Environment variables and shared env groups, build logs, CPU and memory readings, deploy hooks.

**Staff console**
- Four roles with separate permissions, an activity log, and a server page with temperature, load, storage, drive health and recent backups.

**Operations**
- Host setup, hardening, backups and isolated networks written as Ansible playbooks and shell scripts.
- Nightly VM backups with an encrypted off-site copy.
- Health checks that send a Telegram message when something breaks and when it recovers.

## Stack

| Layer | Choice |
| --- | --- |
| Monorepo | pnpm workspaces, Turborepo |
| Web | Next.js 16, React 19, TypeScript, plain CSS |
| Data | PostgreSQL, Drizzle ORM |
| Virtualisation | Proxmox VE (LXC and KVM) |
| App runtime | Docker, Caddy, a dependency-free Node deploy agent |
| Edge | Cloudflare DNS and Tunnel |
| Operations | Ansible, restic, systemd, Tailscale |
| Tests | Vitest |

## Highlights

- **Pull-based deploys:** the build machine only makes outgoing calls to the portal, so it needs no open inbound port.
- **Contained customer apps:** each app gets its own Docker network, memory, CPU and process limits, and `no-new-privileges`. Customer input never passes through a shell on the build machine.
- **Narrow GitHub access:** a GitHub App issues a short-lived, read-only token for one repository, after checking that the person who connected it still has access.
- **Small dependency list:** the portal has five runtime dependencies. Sessions, password hashing and the Proxmox and GitHub clients use Node built-ins.
- **Public access without a public IP:** traffic arrives through Cloudflare Tunnel from behind carrier-grade NAT.

Design notes: [architecture and decisions](docs/architecture.md).

## Status

Early stage. The website and portal are live, and there are no paying customers yet.

Not done or not verified yet:
- VM ordering from the portal has been tested against a fake Proxmox API, not end to end on the live server.
- Python and Dockerfile app deploys are built but not tested.
- Payment is manual UPI confirmation; there is no payment gateway.
- One machine, with no redundancy and no outside uptime check.
- AI services (website chatbot, WhatsApp assistant) are planned, not built.
