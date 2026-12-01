# PulseTMS

PulseTMS is a self-hosted terminal management system for fleets of POS terminals: enrolment and
device identity, remote commands, staged firmware and app updates, live monitoring and alerts, a
fleet map with geofencing, multi-tenant access control and a tamper-evident audit log — in English
and Persian.

This repository is the public showcase for PulseTMS. It contains screenshots and a feature tour
only. The server, operator panel, terminal agents, deployment kit and licensing tools remain
private.

## Creator

Created and owned by Amirsalar Saberi rad.

Website: https://amirsrad.ir

## Screenshots

All screenshots show the operator panel running on a demo fleet. Merchants, terminals, serials,
sites and apps are fictional.

![Fleet overview: terminals needing attention, fleet growth, OTA outcomes and status breakdowns](assets/screenshots/dashboard.jpg)

| Fleet map | Terminals |
| --- | --- |
| ![Fleet map with terminals clustered by area](assets/screenshots/fleet-map.jpg) | ![Terminal list with search, filters, import and export](assets/screenshots/terminals.jpg) |

| One terminal | Staged deployments |
| --- | --- |
| ![Terminal detail with asset record, remote commands, command history and telemetry](assets/screenshots/terminal-detail.jpg) | ![Deployments with canary, waves, failure thresholds and rollback](assets/screenshots/deployments.jpg) |

| Releases | App market |
| --- | --- |
| ![Signed firmware and app releases](assets/screenshots/releases.jpg) | ![App market grouped by brand](assets/screenshots/app-market.jpg) |

| Reports | Config profiles |
| --- | --- |
| ![Fleet reports on reachability, warranty, firmware spread and rollouts](assets/screenshots/reports.jpg) | ![Configuration profiles applied to terminal groups](assets/screenshots/config-profiles.jpg) |

**In Persian too** — a full right-to-left interface with the Jalali calendar:

| Dashboard | Terminals |
| --- | --- |
| ![Persian dashboard](assets/screenshots/dashboard-fa.jpg) | ![Persian terminal list](assets/screenshots/terminals-fa.jpg) |

## What PulseTMS Does

- **Enrolment and identity** — enrolment tokens, approval, per-device identity.
- **Remote commands** — reboot, lock, unlock, pull logs, diagnostics, messages; capability-gated by
  device model, with full command history.
- **Staged updates** — signed firmware and app releases rolled out by canary and waves, with
  failure thresholds and automatic rollback.
- **Monitoring** — live status, telemetry, alert rules, notifications and webhooks.
- **Fleet map** — terminals clustered by area, with geofencing.
- **App market** — apps managed by brand and pushed to terminals; config profiles for groups.
- **Reports** — reachability, warranty, firmware spread and rollout results.
- **Multi-tenant access** — tenants, organizations, users and roles.
- **Tamper-evident audit log.**
- **English and Persian** — full RTL and Jalali calendar.
- **Deployment kit** — one-file server install, activation keys, host hardening, backups and
  monitoring.

## Technology

- Backend: .NET 10 modular monolith with separate API, Worker, Ingestion and Signer hosts
- Operator panel: React, TypeScript, Vite
- Data: PostgreSQL
- Devices: MQTT agents and an HTTPS device API; terminal agents in Rust (Linux, Android, RTOS shells)
- Deployment: Docker Compose

## Repository Scope

Included here: this README, screenshots, a license notice and a language marker for GitHub.

Not included: server and panel source, terminal agents, protocol and PKI contracts, deployment kit,
licensing tools or any customer data.

## Status

PulseTMS is a private project in active development. This repository is public showcase material
only.
