# IoT Safety Checklist System

![IoT Safety Checklist](images/banner.jpg)

> A full-stack IoT system that digitizes pre-shift safety verification for industrial machinery, replacing paper-based processes with an offline-first PWA connected to smart relays that physically interlock machine startup.

![Node.js](https://img.shields.io/badge/Node.js-20-339933?style=flat&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?style=flat&logo=express&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-6-119EFF?style=flat&logo=capacitor&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-3B+-A22846?style=flat&logo=raspberry-pi&logoColor=white)

---

## Overview

A safety system prototype built for a food manufacturing plant, tested end to end; full production rollout is still pending. Operators must complete a digital safety checklist before every shift start — once all points are verified, a smart relay physically enables the machine's start button circuit. **No checklist approval, no machine start.**

The system runs entirely on a Raspberry Pi that acts as both the web server and a local WiFi access point, making it fully **offline** and independent of any corporate network or internet connection.

![Operator app — checklist start screen](images/app-screenshot.png)

---

## Key Features

- **Offline-first PWA** — works on any mobile browser, no install required
- **Hardware interlock** — Shelly 2PM Gen4 relay wired in series with machine start buttons; only closes after checklist approval
- **Photo evidence** — operators capture timestamped photos at critical safety checkpoints
- **3-shift auto-detection** — app detects current shift (T1/T2/T3) based on system time
- **Critical item blocking** — NOK on safety-critical items blocks machine activation and triggers an instant WhatsApp alert
- **WhatsApp alerts** — automatic supervisor notifications via Callmebot API on safety violations
- **Supervisor emergency release** — password-protected bypass with mandatory reason field and full audit trail
- **Surprise photo challenge** — before activation the app picks a random checklist item that needs an extra photo
- **Random mid-shift re-verification** — optional per machine: the relay is dropped at a random time (configurable min/max minutes) and a new checklist is required before the next start
- **Admin panel** — full configuration UI: machines, checklist questions, photo requirements, relay IPs, alert settings
- **Android APK** — packaged with Capacitor 6 for native camera access
- **QR code access** — each machine has a printed QR label; operators scan to open their checklist directly

---

## System Architecture

![System architecture](images/architecture.svg)

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Server** | Node.js 20 + Express 4 |
| **Frontend** | Vanilla JS / CSS / HTML — single-file PWA, no framework |
| **Android** | Capacitor 6 (native camera access) |
| **Process manager** | PM2 |
| **Hardware** | Raspberry Pi 3B+ |
| **IoT relays** | Shelly 2PM Gen4 — Cover profile, REST API |
| **Networking** | hostapd (WiFi AP) + dnsmasq (DHCP + DNS) |
| **Remote access** | Tailscale VPN |
| **Alerts** | Callmebot WhatsApp API |
| **Storage** | JSON flat-file (config + records) + IndexedDB (client-side photos) |
| **File uploads** | Multer → local filesystem |

---

## Project Structure

```
├── server.js                  # Express server — REST API + static file serving
├── package.json
├── capacitor.config.ts        # Android build configuration
├── mobile/
│   ├── index.html             # Operator PWA (self-contained single file)
│   ├── manifest.json
│   ├── jsqr.min.js            # QR scanning library
│   └── ilustraciones/         # Reference photos per machine per checklist item (not in this repo: real plant photos, kept private)
├── admin/
│   └── index.html             # Admin configuration panel
└── scripts/
    └── sync-mobile.js         # Syncs mobile/ assets for Capacitor APK build
```

---

## API Reference

Routes as implemented in `server.js`. "Admin" means the request needs the token returned by `/api/admin/login`.

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| `GET` | `/mobile/`, `/admin/` | — | Operator PWA / admin panel |
| `GET` | `/health` | — | Liveness check |
| `GET` | `/api/machines` | — | Machine list with checklist + relay config |
| `POST` | `/api/machines` | Admin | Save machine list |
| `POST` | `/api/upload` | — | Upload photo evidence (Multer) |
| `POST` | `/api/checklist/save` | — | Save shift record (NOK on critical items fires a WhatsApp alert) |
| `GET` | `/api/checklists` | — | Saved checklist records |
| `GET` | `/api/validation-challenge` | — | Random surprise-photo challenge |
| `POST` | `/api/activate` | — | Server-side checked activation (checks + photos + challenge, then relay on) |
| `GET` | `/api/validate-shelly` | — | Check that a relay is reachable |
| `GET` | `/api/shelly-status` | — | Relay state |
| `POST` | `/api/shelly-switch` | — | Relay on/off (`Cover.Open`/`Cover.Close` or `Switch.Set`) |
| `GET` | `/api/discover` | — | Server IPv4 addresses and port |
| `POST` | `/api/bypass` | Supervisor password | Emergency release, logged with reason |
| `POST` | `/api/admin/login`, `/api/admin/logout` | — / Admin | Admin session |
| `GET` | `/api/admin/verify` | Admin | Token check |
| `POST` | `/api/admin/change-password` | Admin | Change admin password |
| `GET` | `/api/admin/test-shelly`, `/api/admin/scan-shelly` | Admin | Test one relay / scan the subnet for relays |
| `POST` | `/api/admin/shelly-action` | Admin | Manual relay open/close/on/off |
| `GET/POST` | `/api/admin/alert-config` | Admin | WhatsApp alert settings |
| `POST` | `/api/admin/test-alert` | Admin | Send a test WhatsApp message |
| `GET` | `/api/admin/alerts-log` | Admin | Sent alerts |
| `GET/POST` | `/api/admin/supervisor-config` | Admin | Supervisor bypass password |
| `GET` | `/api/admin/bypass-log` | Admin | Bypass audit trail |

--------|-------|-------------|
| `GET` | `/mobile/` | Operator PWA |
| `GET` | `/admin/` | Admin panel |
| `POST` | `/api/admin/login` | Admin authentication |
| `GET/POST` | `/api/admin/config` | Read / write full system config |
| `POST` | `/api/checklist/save` | Save shift record (detects NOK → fires alert) |
| `POST` | `/api/upload` | Upload photo evidence (Multer) |
| `POST` | `/api/bypass` | Validate supervisor emergency password |
| `GET` | `/api/admin/logs` | Retrieve saved checklist records |
| `GET/POST` | `/api/admin/alert-config` | WhatsApp alert configuration |
| `POST` | `/api/admin/test-alert` | Send test WhatsApp message |
| `GET` | `/api/shelly/:ip/status` | Relay status |
| `POST` | `/api/shelly/:ip/open` | Activate relay (Cover.Open) |
| `POST` | `/api/shelly/:ip/stop` | Deactivate relay (Cover.Stop) |

---

## How the Hardware Interlock Works

The Shelly 2PM relay is wired **in series** with the machine's start button circuit. The **Cover profile** includes a configurable `Max Operation Time` — after this window the relay opens automatically.

```
[Checklist approved in app]
         ↓
[POST /rpc/Cover.Open → Shelly relay]
         ↓
[Relay closes → start button circuit is live]
         ↓
[Operator presses start → machine contactor latches]
         ↓
[Shelly opens after the shift timer / Max Operation Time]
         ↓
[Contactor holds — machine keeps running independently]
```

The machine continues running after the Shelly deactivates because the internal contactor self-latches once energized. The Shelly enforces the **authorization window for startup only** — a connectivity issue never stops a running machine.

---

## Operator Flow

```
Scan QR on machine  →  App opens with machine pre-selected
         ↓
Auto-detect shift (T1 / T2 / T3 based on system time)
         ↓
Fill checklist items  →  OK / NOK + photos + numeric fields
         ↓
Critical item NOK?  →  Activation blocked + WhatsApp alert fired
         ↓
All items verified + required photos captured
         ↓
Tap "Enable Machine"  →  Relay closes  →  Operator presses start
         ↓
Shift timer running  →  optional random photo check mid-shift
         ↓
Tap "End shift"  →  record saved with full timestamp audit trail
```

---

## Running Locally

```bash
git clone https://github.com/IKGB105/IOT-Safety-Checklist.git
cd IOT-Safety-Checklist
npm install
node server.js
# → http://localhost:3000
```

When `/data/` doesn't exist (Pi-only path), the server automatically falls back to `./data/` for local development.

---

## Android APK Build

```bash
npm run apk:sync    # sync mobile/ into Capacitor + cap sync
npm run apk:open    # open Android Studio
# Build → Generate Signed APK
```

---

## What I Built

This project involved designing and building a complete system end-to-end:

- **Raspberry Pi as a WiFi access point + web server** for an air-gapped industrial environment with zero internet dependency
- **Single-file PWA** (no build tools, no framework) that works on any mobile browser and packages cleanly into a native Android APK via Capacitor
- **IoT hardware integration** — Shelly smart relays controlled via REST API to physically enforce software-approved safety verification before machine startup
- **Photo evidence pipeline** — Multer upload on server, IndexedDB cache on client, configurable required/optional fields per machine
- **Local DNS + DHCP** with dnsmasq: custom domain resolution, MAC-based static IP assignments for each relay, iptables port redirect
- **Admin panel** for non-technical users to manage machines, checklist items, relay IPs, alert recipients and passwords without touching code
- **Deployment setup** with PM2 (auto-restart, startup hook) and Tailscale for remote maintenance without exposing the Pi to the internet

---

## Known Limitations

This is a working prototype, not a certified safety system. Things to fix before a real rollout:

- **Not a safety function.** The relay gates the *start* circuit only. It does not replace guarding, E-stops or a rated safety relay, and it was not designed or assessed to ISO 13849 / IEC 62061.
- **Activation is enforced in the client.** The operator app turns the relay on through `/api/shelly-switch` after its own checks. `/api/activate` re-checks the checklist on the server, but the app does not use it yet, and it trusts the check/photo data the client sends.
- **Relay endpoints are open on the access point.** `/api/shelly-switch`, `/api/shelly-status` and `/api/validate-shelly` take the relay URL from the request and need no login, and CORS allows any origin. Anyone who joins the WiFi can switch a relay. The fix is to route activation through `/api/activate`, look up the relay URL from the stored machine config instead of the request, and require a per-device or per-operator token.
- **Records and photos are readable without login** (`/api/checklists`, `/uploads/`).
- **Admin auth is minimal:** a single in-memory session token (lost on restart), default password `changeme`, minimum password length 4. Change it on first boot.
- **Critical items are hard-coded** (`[4, 5, 6]` in `/api/checklist/save`) instead of coming from the machine config.
- **WhatsApp alerts need internet.** Callmebot is an external API, so alerts only go out if the Pi has an uplink besides its own access point.
- **Dependency mismatch:** `@capacitor/camera` is `^8.2.0` while the rest of Capacitor is 6 (`camera@8` declares a peer of `@capacitor/core >= 8`). Pin it to the 6.x line, or move everything to Capacitor 8, before the next APK build.

