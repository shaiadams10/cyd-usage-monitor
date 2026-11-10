# CYD CLI Usage Monitor

An ESP32 touchscreen monitor for the Hosyond/LCDWiki E32R40T that displays usage snapshots
from locally authenticated OpenAI Codex, Google Antigravity and Claude Code CLIs plus
account-wide OpenRouter credits and spend. A small Docker-hosted dashboard
manages isolated CLI profiles, private OpenRouter setup, and the CYD API.

## Animated device and browser preview

The physical CYD and WebAssembly preview share `src/ui_motion.h`:

- Home: moving equalizer bars, traveling OpenRouter node highlights, directional screen reveals.
- ChatGPT: 720 ms eased drains/refills with a 90 ms stagger between quota bars.
- Antigravity: blue/orange bars and card entrances staggered 60 ms across the grid.
- OpenRouter: balance arc sweep, exact-cent counters, and chart columns staggered
  55 ms apart, plus a brief arc highlight on refresh.

Changed bars get a traveling highlight. Identical cached readings get one sweep
per 30 seconds, without restarting value transitions. Three-second LAN polling
and provider collection intervals are unchanged. Account updates continue from the currently displayed value without a zero flash.

Navigation uses a 440 ms directional reveal with stationary screens and narrow
newly exposed redraw strips. Repeated requests coalesce; rapid navigation keeps
only the latest destination. Returning to a screen preserves counters and bars
instead of resetting them after arrival. Widget motion pauses during the reveal.
Pressed controls use color feedback without expensive image zoom rendering.

One 33 ms timer uses fixed storage and small redraw regions. Hidden widgets
settle without ambient redraws. Errors cancel OpenRouter motion immediately.
Quota labels show the received reading immediately while bars settle to it.
Serialized HTTP operations use a worker while the UI task keeps LVGL drawing
and sampling touch. Navigation still waits for the current bounded operation;
this is not a device frame-rate guarantee. Update LED flashes no longer block.

Run the normal firmware/server checks plus these commands from the workspace:

```powershell
./cyd-usage-monitor/simulator/build-wasm.ps1 -TestMotion
./cyd-usage-monitor/simulator/build-wasm.ps1
```

The first runs real LVGL tests in Node/WASM for drains, refills, retargeting,
duplicate readings, limits, refresh sweeps, grid values, counters/charts, errors,
and rapid navigation. Generated test files stay under ignored `.pio/`.

## Select the CYD account when sending a desktop message

For a replacement computer, follow the [fresh Windows setup and recovery runbook](instructions/CHAT_ACCOUNT_SWITCH_SETUP.md), including private mappings, startup recovery, and real-message acceptance checks.

Windows can use lightweight local hooks to select an existing CYD account when
sending a message. Codex uses a short-lived hook. Antigravity uses one windowless
Python process sleeping on Windows directory-change notifications, with no
transcript polling or additional model requests. A one-minute health check
refreshes status and checks receiver threads. Neither changes quota collection
or firmware.

- **ChatGPT/Codex desktop:** `UserPromptSubmit` starts a short-lived official
  Codex app-server client and calls `account/read` with `refreshToken=false`.
  It uses the configured desktop Codex home and executable, rechecks identity
  for every submission (including steering within the same turn), and maps the
  normalized email hash to a CYD profile.
  Unknown or ambiguous identities leave the display alone. CLI-originated
  hooks are ignored. The desktop and identity client must share managed local
  authentication; externally managed app tokens and remote tasks are not supported.
- **Antigravity:** the Windows file-event helper selects one configured primary
  account only when its bounded local transcript tail contains a new `USER_EXPLICIT`
  `USER_INPUT` marker. Follow-up messages select again; model continuations
  do not reclaim the display. Antigravity message timestamps determine ordering,
  so delayed transcript writes cannot override a newer Codex submission. Only
  message metadata is retained. The transcript
  adapter is version-dependent and skips unrecognized or stale records. It works
  across projects under the configured local Antigravity brain directories.
  Existing messages at helper startup are ignored. The documented global
  `PreInvocation` hook did not run in the tested desktop installation, so only
  our Antigravity hook is disabled in favor of this fallback.

First configure the existing Windows user settings `CYD_API_TOKEN` and
`CYD_USAGE_MONITOR_NEXT_ACCOUNT_URL`. From the checkout, run:

```powershell
python cyd-usage-monitor/scripts/install-chat-account-switch.py
python -m unittest discover -s cyd-usage-monitor/scripts -p test_chat_account_switch.py
```

The installer copies the helper to `%USERPROFILE%\.cyd-usage-monitor`, saves
private mappings in `chat-switch.json`, and merges backed-up global hooks into
`~/.codex/hooks.json` and `~/.gemini/config/hooks.json`. Existing unrelated hooks
are preserved. Discovery can automatically map enabled Codex accounts whose
labels contain exactly one email address; custom labels without an email need
a private mapping. Multiple profiles for the same email are deliberately
ambiguous. The installer automatically chooses Antigravity only when exactly
one enabled profile exists, unless a valid private choice already exists.

**Review and trust the new Codex hook in the desktop Hooks settings or `/hooks`.**
Installation does not bypass hook trust. The Antigravity helper starts immediately
and on Windows sign-in via the per-user task `CYD Antigravity Messages`; no app
restart or Hooks settings page is needed. Test a message in each app, then switch ChatGPT accounts
and send another message to verify the desktop login and local account query
stay aligned. Current-account smoke checks alone do not prove login switching.

Failures do not block the chat or fall back to a guessed account. Network calls
are limited to the existing private IPv4 LAN endpoint, without proxies,
redirects, or retries. A synchronous Codex hook captures identity before its
model invocation; healthy runs add a short local query and LAN request, while
failures are bounded by the four-second hook timeout. Antigravity selection runs outside its agent process. No prompts, emails, provider credentials, or routing IDs are logged.
The latest-result JSON files remain available. A bounded SQLite journal retains
up to 1,000 diagnostic events, with duplicate/ignored callbacks throttled to one
per source/result per minute. It records local time, source, outcome, failure
stage, duration, and hashed task/account references. The server retains 200
accepted selections and route reports in its existing settings file, including
source attribution for updated desktop and Stream Deck helpers. Old or untagged
clients appear as `device-api`; source tags are diagnostic claims, not identity.
Device route reports do not prove which account pixels were rendered.

```powershell
python cyd-usage-monitor/scripts/chat-account-switch.py --diagnose
Get-ScheduledTask -TaskName 'CYD Antigravity Messages'
Get-ScheduledTaskInfo -TaskName 'CYD Antigravity Messages'
```

`--diagnose` shows the latest 40 local/server records plus watcher status age.
If a Codex Desktop update removes the versioned CLI path recorded during setup,
the hook safely rediscovers the newest bundled `codex.exe` under the standard
desktop installation directory before starting `account/read`.
The history API is Bearer-protected and exists only on the private device
listener. There is no background server polling for diagnostics. Watcher status
refreshes every minute; verify a live process and running task as well as `ready`.
The task runs without elevation, supports battery power, has no runtime limit,
and attempts recovery every minute without launching another running instance.
Deduplication remains one day; old messages are not replayed after downtime.

To disable both integrations, set `enabled` to `false` in the private
`chat-switch.json`. To uninstall, remove only their handler entries from the
two hook files, stop/unregister `CYD Antigravity Messages`, and stop only the
verified helper process. Remove any legacy `CYDAntigravityMessages` Run entry.
Re-run installation after adding accounts, changing the desktop
Codex home, or an update that removes the configured Codex executable. Keep
private settings and backups outside the public checkout.

![CYD displays showing Codex and Antigravity quotas](../docs/images/cyd-usage-monitor-hero.png)

*Illustrative device artwork with example accounts and quota values.*

## How it works

```text
Codex /status + Antigravity /usage + Claude Code /usage + OpenRouter documented read APIs
                            |
       collector (isolated CLI profiles + private management key)
                 |
       normalized telemetry snapshot
           |                         |
 private-LAN CYD API          Access-protected dashboard
 (Bearer token, HTTP)          (Cloudflare Tunnel, HTTPS)
           |
 ESP32-2432S028R / Wokwi
```

Quota collection reads only the Codex, Antigravity and Claude Code CLIs' visible quota panels.
It does not copy browser cookies, `auth.json`, refresh tokens, or provider
credentials, and it does not call private provider HTTP APIs. OpenRouter is a
narrow exception using only its documented credits, key-list, and activity
read endpoints.

### Refresh cadence and freshness

Each CLI profile is refreshed on its own worker thread, so a slow or hung CLI
never delays the other accounts. The account currently selected for the CYD is
refreshed every `CYD_MONITOR_ACTIVE_POLL_SECONDS` (default 30 s); every other
profile waits `CYD_MONITOR_POLL_SECONDS` (default 90 s). Claude has a minimum
five-minute collection interval, including when selected, to reduce `/usage`
refresh throttling. Longer configured intervals are respected. Selecting Claude
does not bypass this minimum; selecting another provider makes it due immediately.
Explicit account checks and wake-up verification can still request additional
CLI panels. Each Claude collection retains its independent-panel confirmation;
the five-minute interval reduces polling but cannot guarantee no provider throttle.
At most
`CYD_MONITOR_MAX_PARALLEL_COLLECTIONS` (default 3) CLI captures run at once;
raise it on a host with spare memory, since each capture starts a full CLI
process. Codex `/status` is requested from six seconds after launch and retried
until independent requests corroborate the panel. Confirmation adds capture time; a parsed startup panel alone is insufficient.

A single failed capture does not blank the display. The collector keeps the
last healthy result alongside the failure, and the CYD keeps showing those
values (with a `retrying` note in the Antigravity ticker) until either the
alert threshold of consecutive failures confirms an outage or the last healthy
result is older than the profile's stale budget (two refresh intervals plus
one 60-second capture). The firmware applies the same idea to its own LAN
polling: a transport failure replaces the quota widgets only after three
consecutive misses, while token rejection still shows immediately.

Codex values require corroboration across separate `/status` requests, allowing
small real consumption between readings. Redraws cannot confirm themselves.
Large drops or refills require another agreeing request; an incomplete latest
panel cannot borrow quotas from an older panel. Unconfirmed or out-of-range
readings retain the previous healthy snapshot under the existing stale budget.
Account switches apply their own bars immediately, while updates to the same
account retain animation. An exhausted weekly allowance is explicitly marked
when five-hour quota remains.

## Hardware & Pin Mapping

The physical firmware target is the Hosyond/LCDWiki E32R40T 4.0-inch
ESP32-32E module: a 320×480 ST7796S SPI TFT, XPT2046 resistive touch sharing
the TFT SPI bus, and an onboard common-anode RGB LED. Some reseller titles
incorrectly call this 4.0-inch model an ILI9341 240×320 display; the detailed
product specification and manufacturer documentation identify ST7796S
320×480. The historical PlatformIO environment name is retained for tooling
compatibility.

### Pin Connections

| Peripheral | ESP32 Pin | Function / Line | Bus / Type | Logic Level |
| :--- | :--- | :--- | :--- | :--- |
| **ST7796S Display** | `GPIO 15` | `CS` (Chip Select) | Shared SPI | 3.3V Logic |
| | `GPIO 2` | `DC` (Data / Command) | Control | 3.3V Logic |
| | `GPIO 13` | `MOSI` / `SDI` | HSPI | 3.3V Logic |
| | `GPIO 12` | `MISO` / `SDO` | HSPI | 3.3V Logic |
| | `GPIO 14` | `SCK` / `SCLK` | HSPI | 3.3V Logic |
| | `GPIO 27` | `LED` (Backlight PWM) | PWM Control | 3.3V Logic |
| **XPT2046 Touch** | `GPIO 33` | `T_CS` (Touch Select) | Shared SPI | 3.3V Logic |
| | `GPIO 36` | `T_IRQ` (Touch Interrupt) | Input (Sensor VP) | 3.3V Logic |
| | `GPIO 14` | `T_CLK` (Touch Clock) | Shared SPI | 3.3V Logic |
| | `GPIO 13` | `T_DIN` / `MOSI` | Shared SPI | 3.3V Logic |
| | `GPIO 12` | `T_DO` / `MISO` | Shared SPI | 3.3V Logic |
| **RGB LED** | `GPIO 22` | `Red` (Active Low) | PWM / Digital | 3.3V Logic |
| | `GPIO 16` | `Green` (Active Low) | PWM / Digital | 3.3V Logic |
| | `GPIO 17` | `Blue` (Active Low) | PWM / Digital | 3.3V Logic |

### Connection Flowchart

```mermaid
flowchart TD
    subgraph ESP32["ESP32-32E (E32R40T)"]
        subgraph HSPI["HSPI Display Bus"]
            G15["GPIO 15 (CS)"]
            G2["GPIO 2 (DC)"]
            G13["GPIO 13 (MOSI)"]
            G12["GPIO 12 (MISO)"]
            G14["GPIO 14 (SCK)"]
            G27["GPIO 27 (Backlight)"]
        end
        subgraph TouchBus["Touch Controller Bus"]
            G33["GPIO 33 (T_CS)"]
            G36["GPIO 36 (T_IRQ)"]
            T14["GPIO 14 (T_CLK, shared)"]
            T13["GPIO 13 (T_DIN, shared)"]
            T12["GPIO 12 (T_DO, shared)"]
        end
        subgraph RGBPins["RGB LED"]
            G22["GPIO 22 (Red)"]
            G16["GPIO 16 (Green)"]
            G17["GPIO 17 (Blue)"]
        end
    end

    subgraph ST7796S["ST7796S 4.0\" TFT (480x320 landscape)"]
        TFT_CS["CS"]
        TFT_DC["D/C"]
        TFT_MOSI["MOSI"]
        TFT_MISO["MISO"]
        TFT_SCK["SCK"]
        TFT_LED["LED Backlight"]
    end

    subgraph XPT2046["XPT2046 Resistive Touch"]
        TP_CS["T_CS"]
        TP_IRQ["T_IRQ"]
        TP_CLK["T_CLK"]
        TP_DIN["T_DIN"]
        TP_DO["T_DO"]
    end

    subgraph RGB["On-Board RGB LED"]
        LED_R["R (Red)"]
        LED_G["G (Green)"]
        LED_B["B (Blue)"]
    end

    %% Display Connections
    G15 -->|🟡 Yellow| TFT_CS
    G2 -->|🟢 Green| TFT_DC
    G13 -->|🔵 Blue| TFT_MOSI
    G12 -->|🟣 Purple| TFT_MISO
    G14 -->|🟠 Orange| TFT_SCK
    G27 -->|⚪ White| TFT_LED

    %% Touch Connections
    G33 -->|🟡 Yellow| TP_CS
    G36 -->|🔴 Red| TP_IRQ
    T14 -->|🟠 Orange| TP_CLK
    T13 -->|🔵 Blue| TP_DIN
    TP_DO -->|🟣 Purple| T12

    %% RGB Connections
    G22 -->|🔴 Red| LED_R
    G16 -->|🟢 Green| LED_G
    G17 -->|🔵 Blue| LED_B

    classDef tft fill:#2563eb,stroke:#1d4ed8,color:#ffffff,stroke-width:2px;
    classDef touch fill:#d97706,stroke:#b45309,color:#ffffff,stroke-width:2px;
    classDef led fill:#059669,stroke:#047857,color:#ffffff,stroke-width:2px;

    class TFT_CS,TFT_DC,TFT_MOSI,TFT_MISO,TFT_SCK,TFT_LED tft;
    class TP_CS,TP_IRQ,TP_CLK,TP_DIN,TP_DO touch;
    class LED_R,LED_G,LED_B led;
```

### Visual Wiring Schematic

```text
    ┌───────────────────────────────────────────────────────────┐
    │                 ESP32-32E E32R40T 4.0"                    │
    │                                                           │
    │  ─── HSPI TFT Display ───                                 │
    │  [IO15] ──(CS)────> [CS]   ┌───────────────────────────┐  │
    │  [IO2]  ──(DC)────> [D/C]  │  ST7796S 4.0" SPI TFT    │  │
    │  [IO13] ──(MOSI)──> [MOSI] │  (480x320 landscape)      │  │
    │  [IO12] ──(MISO)──> [MISO] │                           │  │
    │  [IO14] ──(SCK)───> [SCK]  │                           │  │
    │  [IO27] ──(PWM)───> [LED]  └───────────────────────────┘  │
    │                                                           │
    │  ─── Touch Controller ───                                 │
    │  [IO33] ──(CS)────> [T_CS] ┌───────────────────────────┐  │
    │  [IO36] <─(IRQ)───  [T_IRQ]│  XPT2046 Resistive Touch  │  │
    │  [IO14] ──(CLK)───> [T_CLK]│  Shared with LCD SPI      │  │
    │  [IO13] ──(DIN)───> [T_DIN]│                           │  │
    │  [IO12] <─(DO)────  [T_DO] └───────────────────────────┘  │
    │                                                           │
    │  ─── On-Board RGB LED ───                                 │
    │  [IO22] ──────────> [Red]                                 │
    │  [IO16] ──────────> [Green]                               │
    │  [IO17] ──────────> [Blue]                                │
    └───────────────────────────────────────────────────────────┘
```

The Wokwi layout is retained for simulator development; physical flashing uses
the E32R40T pin mapping above.

---


## Security model

- The dashboard uses HTTP Basic authentication. Set a long, unique
  `MONITOR_ADMIN_PASSWORD`; if it is absent, the service generates a password
  on first start and stores it only in the private data directory.
- `CYD_API_TOKEN` is required. The firmware and server must use the same
  value and it must contain at least 24 characters; requests without it
  receive `401 Unauthorized`.
- Only the browser dashboard is public through Cloudflare Tunnel and an
  identity-based Access policy. The CYD API uses a separate server listener
  published only on the monitor host's private LAN address.
- Dashboard writes require JSON plus a browser-only verification header. The
  physical CYD endpoint remains Bearer-only, while the browser preview uses a
  separate Basic-authenticated endpoint.
- Provider authorization input is consumed from a private one-time inbox. It
  is never included in dashboard status responses, and temporary login URLs,
  device codes, and transcripts are scrubbed when a workflow ends.
- Never forward the LAN device port through a router, reverse proxy, or
  Tunnel. Firmware rejects non-RFC1918 endpoint addresses before attaching
  its Bearer token.
- Keep the Compose data directory and CLI profile directory private. They may
  contain dashboard state, CLI credentials, the OpenRouter Management API key,
  and account usage data.
- OpenRouter setup accepts its Management API key only through the protected
  dashboard. The mode-`0600` runtime secret is never returned to the browser,
  firmware, device API, logs, or CLI subprocesses; removing OpenRouter deletes
  both the key and its normalized snapshot.
- Optional WAHA and TLS SMTP alert credentials remain only in `.env`; the
  dashboard never returns them, and provider CLI child processes do not
  inherit them.
- Removing an account queues deletion of its complete isolated CLI credential
  directory in addition to removing monitor telemetry.

## Setup

### 1. Configure the server

Install Docker Compose, the Codex CLI, Antigravity CLI and Claude Code CLI on a private
Linux host. Clone this repository, then copy the example configuration:

```sh
cd cyd-usage-monitor
cp .env.example .env
```

Set all of the following in the private `.env` file:

- `MONITOR_ADMIN_PASSWORD` — a unique password of at least 16 characters.
- `CYD_API_TOKEN` — a random shared device token of at least 24 characters.
- `CYD_LAN_BIND_ADDRESS` — the monitor host's private LAN IPv4 address.
- `CYD_LAN_PORT` — the host port for the LAN-only device API (default 8001).
- `AGY_HOST_PATH`, `CODEX_HOST_DIR`, `CLAUDE_HOST_PATH`, and `NODE_BIN_HOST_DIR` — absolute paths
  to the host-installed CLI executable/installations.
- Optional WAHA settings if WhatsApp alerts are required.
- Optional `CYD_MONITOR_SMTP_*` settings and
  `CYD_MONITOR_ALERT_EMAIL_TO` for an independent email fallback when WAHA
  cannot deliver an alert.

`CYD_MONITOR_HOST_DATA_DIR` and `CYD_MONITOR_HOST_PROFILE_DIR` default to
ignored `./data` and `./profiles` directories. Assign a non-root
`CYD_MONITOR_UID` and `CYD_MONITOR_GID` if Docker must write files as a
specific host user.

### 2. Configure the Cloudflare Tunnel

The Compose stack includes a pinned, remotely managed `cloudflared` connector.
The dashboard listener is reachable only from `cloudflared` on the private
`monitor-ingress` Docker network. A second, route-isolated device listener is
published only on `CYD_LAN_BIND_ADDRESS`; the collector retains host
networking for its operator-configured local CLI and WAHA integrations.

Run this Compose stack only on the operator-selected origin host. Record that
host and deployment directory in the ignored `.env`; development workstations
must not retain or run the Tunnel token.

See [`instructions/DEPLOYMENT_RUNBOOK.md`](instructions/DEPLOYMENT_RUNBOOK.md)
for the complete login, credential placement, deployment, verification,
rollback, and public-release procedure.

Create only `CLOUDFLARE_DASHBOARD_HOSTNAME`. Use a remotely managed Tunnel
with the dashboard hostname routed to `http://cyd-monitor-app:8000`, followed
by a final `http_status:404` catch-all. Do not create a public device route.

Protect the dashboard hostname with a self-hosted Cloudflare Access
application and an Allow policy containing only the operator's identity.
The dashboard listener deliberately returns `404` for device API paths. The
private listener deliberately returns `404` for dashboard and admin paths.

For one-time API provisioning, create a narrowly scoped Cloudflare API token:

- Account / **Cloudflare Tunnel / Edit** for the selected account.
- Account / **Access: Apps and Policies / Edit** for the selected account.
- Zone / **DNS / Edit** for only the intended DNS zone.
- Zone / **Zone / Read** for only that zone, if the provisioning tool must
  discover its zone ID instead of using `CLOUDFLARE_ZONE_ID`.

Put this management token in the ignored `.env` only while provisioning. It
is not passed to any container and can be revoked afterward. The separate
`CLOUDFLARE_TUNNEL_TOKEN` is consumed only by `cloudflared` on the origin host.

### 3. Start the server and Tunnel

After the remote Tunnel, DNS records, ingress rules, and Access applications
exist, set `CLOUDFLARE_TUNNEL_TOKEN` and start the services:

```sh
docker compose up -d --build
docker compose ps
```

Install the Linux host recovery timer after the first deployment:

```sh
python3 scripts/recover-monitor.py --project-dir "$PWD" --install
```

The deployment user's systemd manager must have lingering enabled so the timer
runs after power restoration without an interactive login. The installer checks
this prerequisite. See [boot recovery and maintenance](instructions/DEPLOYMENT_RUNBOOK.md#boot-recovery-and-maintenance)
for setup, verification and disabling recovery during intentional downtime.
Docker can leave a private-address listener stopped when the LAN address is not
ready at startup, even with `restart: always`. The timer retries every minute
and repairs missing network attachments using the existing local images.

The Compose services run read-only, drop Linux capabilities, enable
`no-new-privileges`, and use bounded PID and temporary-filesystem resources.
Port 8000 is not published by Compose. Port 8001 is bound only to the private
address configured in ignored `.env`. Visit the Access-protected dashboard
hostname, pass the Cloudflare identity check, then sign in as `admin`, create
an account profile, and complete the CLI login flow. The collector stores each
CLI profile in its isolated private directory and polls the displayed account
every 30 seconds and the others every 90 seconds by default, with a five-minute
minimum for Claude in either case (see
[Refresh cadence and freshness](#refresh-cadence-and-freshness)). To enable OpenRouter, use **Accounts / OpenRouter account** to save
a dedicated Management API key and display label. Saving queues an immediate
collection; the monitor never creates, edits, or deletes OpenRouter keys.

### 4. Configure the CYD firmware

Copy `include/secrets.h.example` to the ignored `include/secrets.h`. Set
`TELEMETRY_SERVER_URL` to the monitor's private RFC1918 IPv4 address and LAN
port, ending in `/api/v1/cyd-status`, and set `TELEMETRY_API_TOKEN` to the same
value as `CYD_API_TOKEN`. Firmware refuses HTTPS, public IP addresses, and
hostnames so it cannot accidentally send the reusable token over the public
Internet. Keep the LAN trusted and do not configure router port forwarding.
The ESP32 holds only the monitor endpoint and its device token—not provider
credentials.

Build and upload with PlatformIO:

```sh
pio run -e esp32-2432S028R
pio run -e esp32-2432S028R --target upload
```

For port discovery, first-device setup, safe verification, troubleshooting,
and credential-loss response, follow
[`instructions/FLASHING_GUIDE.md`](instructions/FLASHING_GUIDE.md). The
protected dashboard also includes a **Utilities** tab with the same quick
workflow, a Wokwi keyboard-shortcut cheat sheet, and a link to the canonical
guide.

The build uses Espressif's standard `min_spiffs` partition table. This retains
two OTA-capable application slots while giving the LVGL firmware substantially
more room than the default layout; the monitor does not use SPIFFS.

On every boot the CYD now opens a pastel **CYD Apps** launcher instead of
entering telemetry directly. Wi-Fi connects in the background while the menu
remains responsive. Tap **Usage Monitor** for the selected Codex/Antigravity/Claude
account or **OpenRouter** for the independent credits-and-spend screen, then use
the Home button in either header to return to the launcher. The OpenRouter app
shows remaining credits, today/week/month spend, seven completed UTC days, and
the top model for that seven-day window. Each app polls cached LAN telemetry
every three seconds only while visible; upstream collection remains on the
90-second host schedule.

Because the CYD is an always-powered, latency-sensitive LAN display, its Wi-Fi
station runs with ESP32 modem sleep disabled. This avoids DTIM/listen-cycle
delays and removes a common source of missed traffic at the cost of a small
increase in power consumption. Disconnect events record their numeric ESP-IDF
reason, readable name, connected RSSI, and channel on the private serial log so
an RF, access-point, authentication, or driver issue can be distinguished.
Recovery is staged to avoid turning a brief AP interruption into a reboot: the
framework first gets 30 seconds to recover normally, explicit reconnects then
run every 30 seconds, the station radio is reinitialized once after two
minutes, and a full device restart is used only after five minutes. The final
restart is allowed only when the current boot previously held a valid
connection, preventing reboot loops during an AP outage or bad configuration.

Codex collection confirms quota values across separate read-only `/status`
requests before publishing them. Small real consumption between requests is
allowed; startup corrections and large changes need another confirming read.
Only the latest account panel is parsed, and a partial 5-hour/weekly panel is
never combined with an older panel. Missing or invalid quotas show an error,
rather than full allowance. During an unconfirmed retry the CYD labels retained
values **Last confirmed**; expired snapshots show an error.

Quota bars immediately take the selected account's own values on account
switches, with animations retained for updates within that account. A depleted
weekly limit shows **WEEKLY QUOTA EXHAUSTED** even if the separate 5-hour window
still has allowance. This does not activate any usage-limit resets.

For Codex profiles, Usage Monitor shows the current rolling 5-hour allowance
and weekly allowance together. Each Codex dashboard card also shows available
usage limit resets beside Credits, read from the CLI startup notice captured
with `/status`. If no count is reported, the card says **Not reported** rather
than assuming zero. This is informational; collection never activates a reset
or opens Codex `/usage`. The physical CYD and its LVGL browser preview show
white **Resets:** and **Credits:** headings with blue value badges in the Codex footer, with **Not reported** when
the CLI does not provide a count. Firmware builds compile only the canonical
`src/main.cpp` entry point, so local duplicate backup sources are excluded.
Selecting any CLI account with **Show on CYD**,
or choosing **Show on CYD** on the OpenRouter card, queues a private
dashboard-to-device command and updates the browser LVGL preview immediately.
The physical CYD receives that route on its next three-second LAN poll.

The preview rail also includes **Flip physical screen 180°**. This persists the
setting on the monitor server and in the CYD's nonvolatile storage, so the last
orientation survives device restarts and temporary network loss. The browser
preview deliberately remains upright and shows a `0°` or `180°` physical-panel
indicator instead. Physical touch input is transformed with the panel, so its
controls remain aligned when the unit is mounted upside down.

The physical resistive panel uses TFT_eSPI's complete five-value calibration,
including its rotation and inversion flags. Launcher artwork is deliberately
non-clickable so taps reach the Usage Monitor or OpenRouter tile beneath it;
the header Home controls use enlarged touch targets for reliable finger input.

### 5. Optional local UI preview

The dashboard includes an interactive LVGL WebAssembly preview built from the
shared CYD visual assets and launcher behavior. It renders Codex's 5-hour and
weekly limits and synchronizes launcher, Usage Monitor, OpenRouter, Home, and
account-selection actions with the physical unit. A physical touch reports its
new route to the monitor, and the next dashboard refresh follows it; clicking
the browser preview sends the same route back to the CYD. Usage Monitor's Next
control selects the following saved CLI profile for both displays. The preview stays in the
right-hand dashboard rail at normal desktop widths and scales the logical
320×240 display to 340×255 for easier inspection. The WebAssembly-only
Antigravity grid uses additional edge gutters so all four cards remain fully
visible without changing the physical CYD layout. Rebuild it after changing
`simulator/lvgl_cyd_sim.c`:

```powershell
.\simulator\build-wasm.ps1
```

The simulator build requires Emscripten 3.1.74. Set `EMSDK_ROOT` when emsdk is
not installed under the default per-user `.tools/emsdk` directory.

`diagram.json` and `wokwi.toml` support optional Wokwi firmware simulation.
Wokwi's private IoT gateway can reach the monitor server on the local network.
It uses the same fast LAN-only firmware target as the physical CYD.

Build the binary referenced by `wokwi.toml`:

```powershell
pio run -e esp32-2432S028R
```

Restart Wokwi after every rebuild. The server and firmware reuse the local
HTTP/1.1 connection across three-second status polls. The account-change endpoint
returns the new telemetry in its response, avoiding a second request. Focus the
Wokwi Serial Monitor and use these semantic touch shortcuts:

- `U` opens Usage Monitor from the launcher.
- `O` opens OpenRouter from the launcher.
- `H` returns to the launcher.
- `N` switches to the next account while Usage Monitor is open.
- `?` prints the shortcut cheat sheet in the Serial Monitor.

The legacy space shortcut still switches accounts for compatibility. The same
cheat sheet is available in the protected dashboard's **Utilities** tab. The
first fetch occurs when Usage Monitor opens or as soon as the background Wi-Fi
connection becomes ready. A `[NET]` diagnostic indicates a wrong LAN address,
unreachable server, or closed port.

### Stream Deck account cycling

Verify Windows helper security with
`python -m unittest discover -s cyd-usage-monitor/scripts -p test_stream_deck_security.py`
from the workspace root. Tests use synthetic credentials and a temporary local
HTTP server; they do not contact the real monitor.

Both Windows helpers validate a canonical private IPv4 endpoint and disable
proxies, redirects, and automatic Windows authentication before sending the device
token. Network failures expose only a generic diagnostic.

Button presses use native in-process HTTP with bounded timeouts and no automatic
cycle retry. Existing button paths, account IDs, and user environment settings
remain compatible. PowerShell is retained for `-ListAccounts` and diagnostics.
The helper accepts only a private IPv4 HTTP endpoint, matching the device API.
VBScript must be enabled on Windows; it is deprecated by Microsoft.

The CYD checks commands every 400 ms, retaining a persistent HTTP client and
backing off failed command polls up to 10 seconds. Cached quota refresh remains
3 seconds; provider collection frequency is unchanged. LAN connection/read
limits are 500/750 ms; network I/O still runs synchronously, so stalls can delay
touch/rendering. The browser retains its independent 1.2-second refresh.
`GET /api/v1/display-command?after=<last-command-id>` includes `telemetry` for a
new Usage command only. An empty `after` requests the initial payload; omitting
it preserves the legacy response. Command/profile snapshot reads and account
selection writes are protected by the storage transaction lock. Older servers
remain usable through the firmware's separate quota-fetch fallback.


For one button per account, find each profile's ID on the protected web dashboard
under the **Overview** or **Accounts** tab (each profile card displays a monospace ID chip
with a one-click **Copy** button), or discover current profiles via PowerShell:

```powershell
& "<checkout>\cyd-usage-monitor\scripts\stream-deck-next-account.ps1" -ListAccounts
```

The list shows stable `id`, display `label`, `provider`, `enabled`, and
`active`. Use an enabled account's ID as one additional argument on its
windowless Stream Deck button:

```text
//B //NoLogo "<checkout>\cyd-usage-monitor\scripts\stream-deck-next-account.vbs" "<profile-id>"
```

Only the account ID differs between buttons; the URL and token use the same
Windows environment variables below. Labels use a custom dashboard label when
set, otherwise the collected account name (including the remembered name during
collection errors), and finally the provider until an account name is known.
No account names need to be hard-coded or saved as manual labels.
Re-run discovery after adding accounts.
Renaming a label does not change its ID; deleting and recreating an account
requires updating its button. Pressing the same button again keeps that account
selected. Omit the ID to retain next-account cycling.

The private Bearer-protected device listener exposes `GET /api/v1/accounts`
for discovery and `POST /api/v1/select-account` with JSON
`{"profile_id":"<profile-id>"}` for selection. Selection returns
`{"status":"ok","profile_id":"<profile-id>"}` after queuing the Usage
Monitor display command; the physical device applies it on its next command
poll. Unknown or disabled IDs return 404 without changing the selection.
These routes are unavailable on the public dashboard listener. Discovery
returns configured labels, not CLI credentials or profile directories.

`scripts/stream-deck-next-account.vbs` provides a windowless Stream Deck entry
point that sends HTTP directly through Windows WinHTTP; it does not start PowerShell. It cycles to the next enabled
Codex or Antigravity profile without flashing a console or placing the private
device token in the button configuration. Configure these Windows **user**
environment variables outside the repository:

- `CYD_API_TOKEN` — the same private token used by the monitor and firmware.
- `CYD_USAGE_MONITOR_NEXT_ACCOUNT_URL` — the private LAN URL ending in
  `/api/v1/next-account`.

In Stream Deck's **Open / Run Application** action, select
`C:\Windows\System32\wscript.exe` as the application and use these arguments
(adjust the checkout path if needed):

```text
//B //NoLogo "<checkout>\cyd-usage-monitor\scripts\stream-deck-next-account.vbs"
```

Each press rotates only through enabled CLI usage profiles, makes the selected
profile active, and commands the CYD and browser preview to open Usage Monitor.
The `server/static/cyd-monitor-cycle-icon-*` and
`cyd-monitor-cycle-badge-icon-*` families provide 32, 180/192, 512, and 1024 px
button artwork for this action. The matching `cyd-monitor-sync-icon-*` family
is available for dashboard/device synchronization shortcuts.
The endpoint is available only through the private Bearer-protected device
listener; never substitute the public dashboard hostname or expose that
listener through Cloudflare Tunnel, port forwarding, or a public proxy.

## Optional WhatsApp alerts and email fallback

The collector can send one WhatsApp alert when a profile has failed for three
consecutive collection cycles and one recovery message after the next
successful collection. Fewer than three incomplete CLI captures remain in the
protected incident history but recover silently, avoiding false failure and
recovery pairs for transient provider screens. Set
`CYD_MONITOR_ALERT_FAILURE_THRESHOLD` to change the confirmation count (1–10),
and set `WAHA_URL`,
`WAHA_API_KEY`, `WAHA_SESSION`, and `WAHA_ALERT_CHAT_ID` in the private `.env`
file. The dashboard stores only the group routing ID; it never exposes the
WAHA API key. Set `CYD_MONITOR_TIMEZONE` to an IANA timezone such as
`America/New_York` to ensure provider CLI quota resets (such as Codex
5-hour and weekly limits), container system time, and alert timestamps use
local time; it defaults to UTC.

Antigravity quota retries send Escape only after the current request has rendered
a complete quota panel. Escape on the CLI sign-in screen logs out and removes
the saved session, so startup or network failures must never receive this key.
If a previous collector already removed the session, reconnect the existing
profile through Accounts after updating the collector.

Failure alerts use WhatsApp formatting and include the first detection time,
the number of consecutive failed collections,
observed parser/CLI symptom, privacy-safe capture counts, a diagnostic ID, the
poll interval, and the exact automatic action that will occur. Recovery alerts
report the interruption duration and distinguish a later successful poll from
an actual reconnect or credential change.

Failed WAHA sends remain pending and are retried on later failed collections.
Fallback email is deduplicated by account and outage start time, so changing
failure counts, diagnostic captures, or retries from another account cannot
send another email for the same incident. A new outage can send a new email.
If the failure notification was never delivered, the collector suppresses the
otherwise confusing recovery message. A red **WAHA delivery failing** status
on the Overview means routing is configured but the WAHA session or endpoint
is unavailable. Restore the session in WAHA (scan its QR code when the session
reports `SCAN_QR_CODE`), then use **Alerts → Send test alert** to verify delivery.
This status means WhatsApp pairing is required; restarting the monitor cannot
complete it. On your phone, use **WhatsApp → Linked devices → Link a device**
and scan the current QR in the WAHA dashboard for the configured session.

Antigravity confirmation closes its scrollable `/usage` modal before requesting
another panel. This lets real quota refills be independently confirmed rather
than repeatedly rejecting them against an older snapshot.

For an independent fallback, open **Alerts → Email integration** and choose
**Gmail / Google Workspace** or **Custom TLS SMTP**. Gmail preconfigures
`smtp.gmail.com:587` with STARTTLS and expects a dedicated 16-digit app
password; custom mode supports transactional SMTP providers and implicit TLS.
The submitted credential is atomically stored as mode `0600` in the private
runtime data volume and is never returned to the dashboard or status API.
After saving, use **Send test email** to validate the complete route.
The dashboard refreshes live telemetry in the background, but an in-progress
email form remains untouched until Save succeeds so moving between fields does
not discard the draft.

Operators who prefer configuration-as-code can instead set a dedicated
TLS-capable SMTP account in the private `.env` with `CYD_MONITOR_SMTP_HOST`,
`CYD_MONITOR_SMTP_PORT`, `CYD_MONITOR_SMTP_SECURITY` (`starttls` or `tls`),
`CYD_MONITOR_SMTP_USERNAME`, `CYD_MONITOR_SMTP_PASSWORD`,
`CYD_MONITOR_SMTP_FROM`, and `CYD_MONITOR_ALERT_EMAIL_TO`. If WAHA rejects or
cannot reach a notification, the collector sends one deduplicated email with
the WAHA error and original monitor alert. Environment settings override and
lock the dashboard form so there is one unambiguous credential source. SMTP
acceptance cannot guarantee final inbox delivery; use a dedicated
transactional SMTP credential or app password and monitor the dashboard's
independent email-delivery health.

Google OAuth is not used for this alert-only integration: it requires a Cloud
project, consent application, redirect URI, Gmail scopes, verification in some
cases, and refresh-token lifecycle handling. This monitor needs only outbound
SMTP, so a revocable app password or provider-specific SMTP key has a smaller
operational surface.

New Codex CLI releases can display an interactive self-update choice before
the `/status` panel. Scheduled collection selects **Skip** once for that
capture, allowing quota parsing to continue without modifying the read-only
collector container. This responder is in the common Codex profile path, so
existing and newly added profiles receive the same behavior. After any
successful capture, the collector records the CLI-visible account identity;
later failures continue to name that account in the dashboard, device payload,
incident history, and alerts. Upgrade the host's Codex installation separately
during a planned maintenance window.

The protected dashboard's **Alerts** view includes a searchable **Diagnostic
events** timeline. Filter by provider/outcome or search an attempt ID, evidence
ID, or failure category; load older pages without losing the current page.
The private mode-`0600` `collector-events.sqlite3` database retains up to 30
days or 100,000 events, whichever comes first. Scheduled and manual reads record
start/completion, duration, CLI version when its banner is present, request count, exit/timeout reason, confirmation
state, error category, safe exception locations and related evidence. The same
structured events appear in Docker logs with hashed account references. Compose
explicitly rotates each service's Docker logs at three 10 MB files.
`GET /api/v1/diagnostics` requires dashboard administrator authentication and
is unavailable on the device listener. It never returns raw terminal output.

Incident history retains every open outage plus the latest 50 recovered ones.
It preserves first and latest diagnostics instead of replacing the original
symptom on every retry. Private `.collector-debug/` JSON captures retain the
latest 200 failures plus evidence referenced by retained incidents (each capture
is capped at 32,000 characters). URLs, accounts, secrets, network addresses,
filesystem paths and long opaque values are redacted. Captures stay host-only;
use the diagnostic ID to locate them. Already-pruned historical evidence cannot
be reconstructed by the upgrade.

Collector health uses a ten-second heartbeat; a heartbeat older than 45 seconds
is stalled. Docker checks it using `python3 /app/collector.py --healthcheck`.
An app listener being healthy does not mean collection is healthy. Browser
disconnects are logged without noisy tracebacks or client addresses.
Antigravity native logs contribute a redacted error hint to failed captures;
this is a diagnostic clue, not proof of the quota failure's root cause. Hourly
maintenance retains at most 200 recognized dated native CLI logs or seven days,
preserving the active log and files younger than five minutes. It does not
touch authentication, settings, unrelated logs, or symlink targets.

A finished Antigravity `/usage` modal may report only one model group. The
reported group stays live; the missing group shows **N/A / Not reported by CLI**
in the dashboard, physical CYD and LVGL preview. No missing quota defaults to
0% or 100%. A truncated modal or incomplete reported group still fails collection.

An omitted group can indicate an outdated CLI. On October 16, 2026, the same
account's `agy` 1.1.11 `/usage` omitted Gemini in both the TUI and its official
print-mode JSON output; the verified 1.4.0 release restored both quota groups.
The existing parser correctly reads the 1.4.0 panel, including decimal values
and reset times. Check **Alerts → Diagnostic events** for the captured CLI
version before interpreting a missing group as an account restriction.

CLI binaries are mounted read-only, so their self-updaters cannot maintain the
host installation. Stage updates from the [official Antigravity installer](https://antigravity.google/docs/getting-started/),
verify its release checksum, preserve the old binary, and test `/usage` with
the isolated profile before replacing `AGY_HOST_PATH` on the monitor host.
Recreate the collector after replacing a file bind mount; restarting alone
may retain the old inode:

```sh
docker compose up -d --no-deps --force-recreate cyd-monitor-collector
```

Confirm a fresh complete snapshot and the running CLI version after the
update. Keep the old binary for rollback. Google currently documents the
removal of Claude Sonnet/Opus 4.6 and GPT-OSS on November 2, 2026; this does not
mean Gemini quotas should disappear. Follow the provider's [current model documentation](https://antigravity.google/docs/models)
for model availability rather than hard-coding a removal date into the parser.

Codex quota reads disable paste-burst detection, connector startup and startup
update prompts in the isolated collector invocation. This prevents overlapping
or malformed `/status` input during TUI startup, while retaining independent
quota confirmation. During a short retry, the reset time remains **Resets ...**,
the device heading shows **Retry**, and the dashboard explicitly labels last
confirmed values with the failure reason. Confirmed outages and stale readings
remain unavailable rather than appearing current. Updates to the host CLI
remain an operator maintenance task.

The deferred [Codex wake-up plan](instructions/CODEX_WAKEUP_PLAN.md) records the
reset-aware schedule and durable duplicate-send limits. Luna starting the
window is operator-confirmed. This release implements no wake-up messages.

## Development checks

```sh
python -m unittest discover -s server -v
pio run -e esp32-2432S028R
```

For server changes, also start the stack with a private test configuration and
verify an authenticated dashboard request plus a CYD API request with a valid
Bearer token.

## Repository hygiene

Tracked source and configuration contain no real credentials, personal
endpoints, routing IDs, or operator account data. The promotional screenshot
uses illustrative account labels. Do not commit `.env`, `include/secrets.h`, `data/`,
`profiles/`, generated build output, or private keys. See `AGENTS.md` and
`instructions/TOKEN_GUIDE.md` for the project maintenance and authentication
rules.

Pinned PlatformIO, library, Docker, and Emscripten versions make local and CI
builds repeatable. The production server image is pinned to
`python:3.14.0-slim-bookworm`. GitHub CI runs server/API tests, Compose and
Docker checks, the firmware build, and a clean WebAssembly regeneration with
JavaScript syntax and semantic module-export ABI smoke checks. The ABI check
uses the generated Emscripten wrapper rather than optimization-dependent raw
WASM export names.
Tests keep all runtime state in temporary directories so clean Linux and
Windows runners do not depend on host paths or permissions. Simulator sources
are sorted and path-normalized before compilation; generated binaries can still
differ between operating-system toolchain environments while remaining
functionally equivalent.

Provider names belong to their respective owners. The tiny RGB565 pictures are
unofficial project-created compatibility artwork; see the repository
[`NOTICE.md`](../NOTICE.md) for the non-endorsement and trademark notice.

## License

This project is released under the repository's
[MIT License](../LICENSE).

### Distinguishing Wi-Fi and server failures

The device reports Wi-Fi association separately from an unreachable monitor.
Failed periodic telemetry requests back off from 3 seconds to at most 30 seconds;
command polling retains its separate failure backoff. Successful reads restore
normal polling. While data is already on screen, the error card appears only
after three consecutive failed polls (serial `[NET]` lines report the streak),
so a single LAN hiccup or a busy monitor host does not flash an error. Serial `D` and periodic `[DIAG]` entries report uptime, Wi-Fi
status/disconnect count, RSSI, heap/stack headroom, HTTP counts and redraw timing.
`[BOOT] reset_reason` helps distinguish resets from connection failures. These
logs omit credentials, account identity, and network addresses.

If Docker reports `cannot assign requested address` for its device port, compare
`CYD_LAN_BIND_ADDRESS` with the server's assigned LAN interface address, then
update private configuration and the firmware endpoint. Reserve the server's
LAN address in the router to avoid DHCP changes. A healthy container-internal
listener alone does not prove the published LAN endpoint is reachable.

When the monitor server LAN address changes, also update the Windows user
setting `CYD_USAGE_MONITOR_NEXT_ACCOUNT_URL`. Stream Deck and desktop-message
helpers read this shared setting on each invocation; firmware configuration
alone does not update it. No Stream Deck restart is needed for these helpers.

Collector tests isolate runtime storage and inherited notification credentials;
they do not require a writable production `/app/data` directory.


## Claude Code accounts

Claude Code subscription accounts use the official CLI's `/usage` panel, with
no inference prompts during quota collection. In **Accounts**, choose **Claude
Code**, add a profile, and complete the official browser sign-in. Paste a returned
authorization code only into the protected connection form when requested.
Each account has an isolated HOME and `CLAUDE_CONFIG_DIR`; workstation credentials
are never copied. See [authentication setup](instructions/TOKEN_GUIDE.md).

The dashboard, CYD and LVGL preview show 5-hour and all-model weekly remaining
percentages and the reset text actually reported by Claude. A missing reset is
unavailable. Weekly exhaustion remains visible even when the 5-hour quota is full.
Cached/last-known CLI panels cannot become new confirmed readings. Collection
corroborates independent panels and checks account identity before and afterward.

On the Linux deployment host, install a signed/checksum-verified official native
Claude Code binary and set `CLAUDE_HOST_PATH` in the ignored `.env`. Compose mounts
it read-only and sets `CLAUDE_BIN`; recreate the collector when replacing it.

## Wake-up scheduling

Open **Wake-ups** from the dashboard for a phone-friendly interface with separate
**Send now** and **Schedules** views. Select connected accounts, choose a one-time
or recurring local time and timezone, and review the exact model and availability
shown for each provider, then choose the exact model and reasoning. The editable message defaults to `say OK` (up to 500 characters); no tools or project
context belong in a wake-up. Schedules survive restarts but do not replay missed
runs after downtime. The master stop starts off.

Immediate and scheduled actions share a private SQLite ledger. Each attempt is
reserved durably before launch, with account identity deduplication across profiles,
a minimum five-hour-plus-two-minute interval, and at most five attempts per rolling
24 hours. Repeated clicks use idempotency keys. Failed, uncertain and interrupted
attempts count toward the same limits and are never replayed.
Scheduled sending attempts once when a fresh healthy same-account panel reports
available weekly quota, including active or unclear five-hour windows. Explicit Send
now requests attempt one prompt regardless of window/quota state, retaining
identity, freshness, model and durable duplicate-attempt guards. Unsupported or
unverified model/retry controls are shown as unavailable, without model fallback.
A reserved attempt is already in flight and may finish after Stop is pressed.
These controls provide at-most-one attempts, not guaranteed exactly-once delivery
by an external provider. Preserve `wakeups.sqlite3` and `.wakeups-initialized`
together in private runtime backups; losing or corrupting the ledger stops sending.
See [wake-up safeguards](instructions/CODEX_WAKEUP_PLAN.md).

Choose **model and reasoning per provider** before sending or saving a schedule.
The same explicit choices apply to all selected accounts of that provider. The
CLI-discovered model list includes supported effort levels, and each account's
access is checked before its prompt. A missing model or unavailable reasoning
fails that account without fallback. Jobs preserve their original choices;
existing schedules without choices require review and editing.

Outcomes are logged per account and delivered in one grouped visual summary per run
through configured alerts, including successes and ordinary skips.
Other accounts in the current batch continue. Recurring schedules stay active
after a failed or uncertain result and run again at their next planned time.
An account still inside its safety interval is skipped for that occurrence.
Schedules already paused under the previous behavior need one manual **Resume**.
Antigravity exposes no native retry-count setting: the sender stops on
reported retry/error/tool activity and after a 27-second deadline; an unreported
internal transport retry cannot be ruled out. Codex uses zero HTTP/stream retry
controls and the same bounded output guard; Claude disables retries and fallback.
The monitor itself never resubmits a failed prompt. Native retry controls and
bounded execution follow the installed CLI's verified capabilities; the guarantee is one submitted prompt, not a claim of exactly one
internal provider HTTP request.

The dashboard and shared physical/browser displays now use distinct themes:
Claude has warm charcoal, terracotta and a burst mark; Codex has charcoal,
emerald and an OpenAI-inspired monoline mark. Compact reset text omits the long
IANA timezone suffix while private snapshots retain the original timezone.

Claude profile IDs are also accepted by the PowerShell/VBScript Stream Deck direct-selection helpers. Update deployed helper copies before assigning a Claude profile ID.

Claude quota collection uses granular error-reporting and updater controls: broad
traffic/telemetry disable flags can suppress the CLI feature fetching required by
`/usage`. Native cursor-rendered panels are normalized before parsing, and first-run
workspace approval is restricted to the collector-owned empty directory.

### Readable quotas and current wake-up models

ChatGPT and Claude use the same balanced two-card quota layout on the dashboard,
physical CYD and browser preview. Larger high-contrast remaining bars and percentage
labels emphasize both windows equally. ChatGPT retains its credits, available
reset count, plan and window reset times.

Wake-up model choices come from the installed official CLI, refreshed every five
minutes and independently checked per account. No model family is hardcoded into
the picker. An outdated CLI can return an outdated catalogue: update the collector's
configured official binary after verification, then recreate the collector so its
read-only bind mount receives the new binary. The November 4 rollout uses integrity-verified Codex 0.166.0 for
model discovery and sending, reporting current GPT-6 models alongside available
5.6 choices. `CODEX_WAKEUP_HOST_DIR` optionally mounts this newer official install
(defaults to `CODEX_HOST_DIR`); `CODEX_HOST_DIR` retains the quota-compatible CLI.
A same-account comparison found 0.147.0 reports the banked-reset notice while
0.166.0 omits it, so quota collection remains on 0.147.0. Both CLIs use the same
isolated official profile; no credentials are copied or parsed. Retired/unavailable selections fail visibly without
fallback. Internal hidden models and delegation-only Ultra effort are omitted from
this bounded wake-up feature.

The shared **Message** field applies to both Send now and Schedule. It defaults to
`say OK`; keep custom text short. The review shows the exact message before an
immediate send; saved schedules retain their own text and restore it when edited.
Plain text is passed as one argument, with no shell interpolation or automatic
resend. Empty, overlong, control-character, CLI-option and slash-command inputs
are rejected before queuing. Duplicate request IDs include the exact message.
Old queued jobs/schedules preserve their original `say okay` text during migration.
Custom text remains in the protected private ledger, rather than alert or console
logs. Editing a schedule cancels any old unreserved jobs from that schedule.

### Managing wake-ups on mobile and desktop

Open **Wake-ups** in the dashboard navigation to see your saved schedules first.
Each schedule card shows its name, large local time, selected weekdays, timezone,
status, account/provider icons, models and reasoning, exact message and next run.
Use **Edit schedule**, **Pause/Resume** or **Delete** directly on the card. Deletion
asks for confirmation and keeps saved activity. Filter to active or paused/completed
schedules without changing them. When the master control is stopped, enabled
schedules show **Ready** and their planned time; they do not send.

**New schedule** and **Send now** open separate focused forms. Search and select
accounts grouped by provider; hidden search results retain their selection.
Models apply across selected accounts from the same provider. Saved schedules
restore their accounts, choices, exact message and timing when edited. A new form
starts fresh. **Activity** shows per-account results and safe failure reasons;
successful immediate requests open that view automatically. Sending safeguards,
CSRF protection and durable duplicate guards are unchanged.

The wake-ups navigation uses the dashboard's existing item dimensions, typography
and active indicator. Its Overview, Accounts, Alerts and Utilities links return to
the corresponding dashboard section. Provider icons are local SVGs, with no remote
image requests: the OpenAI knot and Claude burst come from
[Simple Icons](https://github.com/simple-icons/simple-icons), and Antigravity uses
[Google's official mark](https://antigravity.google/favicon.svg). Icon source URLs
are retained in the assets. Marks identify their respective providers.

### Wake-up summary notifications

Every completed scheduled run or **Send now** request creates one durable summary,
covering successful, skipped, failed and unconfirmed accounts. Scheduled summaries
retain the schedule name and planned local time; Send now summaries explicitly
identify an immediate request. Results are grouped by provider and selected model,
with account names, reasons and an aligned next-reset column.

The collector renders a JPEG from a local template, local provider icons and the
pinned Pillow dependency (`python -m pip install -r server/requirements.txt` when
running server tests from this project). Rendering makes no AI or external asset
requests. WhatsApp receives one image message with a text caption through WAHA's
[documented sendImage API](https://waha.devlike.pro/docs/how-to/send-messages/).
If WhatsApp delivery fails, the existing deduplicated email fallback includes the
same image, an HTML inline preview and the complete plain-text summary. Email-only
configuration works too. Rendering failure falls back to text. No channel is
reconfigured, and collection-outage notification behavior is preserved.

Reset times use `CYD_MONITOR_TIMEZONE`, including daylight saving changes. After
one successful prompt, a separate read-only CLI quota check tries to confirm the
reset on the same account. Confirmed reset times are aligned in the report’s right column. When the window
was confirmed idle but post-send verification cannot finish, the receipt shows a
labelled **Estimated** reset based on completion plus five hours. Existing or
unconfirmed windows never acquire an assumed new five-hour reset. This is an estimate, not a provider
promise. Failed/unconfirmed sends never invent a confirmed reset. Raw CLI times
without an epoch are shown only in their reported timezone.

A fresh same-account reset clock is retained as **CLI reported** even when the
quota still rounds to 100% and window activity is uncertain. Activity shows
**Sent once** immediately after completion, then updates its next-reset line.
Up to three read-only reset checks overlap across accounts; they never submit a
prompt or change a successful send into a failure. One final receipt still
waits for those checks and contains all account outcomes.

A run is queued for notification atomically with its final results. Each receipt
is claimed durably before external delivery, so concurrent workers and restarts
cannot send one alert per account or replay uncertain delivery. Delivery failure
remains visible in Activity; an accepted alert is not automatically sent again.
If a worker crashes, expired work is closed with saved account results and any
unconfirmed reservations, summarized once, and never reclaimed for inference.
Missed queued starts are reported as skipped rather than sent late.

The master enabled/disabled preference is persisted in the existing private SQLite
ledger and restored after process/container restarts. Normal sending failures,
notification failures and restarts do not change that preference. A detected clock
jump holds sending separately and keeps the saved preference; fix the clock, then
stop and enable wake-ups to acknowledge the hold. Missing/corrupt storage fails
closed and must be restored with its initialization marker; it must never be
replaced to clear safety history.

The visual template is checked with seven Codex accounts, one Antigravity and one
Claude account, plus 50-account batches, long names, missing reset readings and
mixed outcomes. The report keeps confirmed times and estimates distinct, with
one timezone label at the top. Up to 50 account outcomes fit one bounded JPEG; custom prompt text is
never included in a notification image or caption.

### Provider defaults and explicit Send now

A confirmed failed request and an unconfirmed attempt have distinct guarded
results. A request blocked during the safety interval shows the previous confirmed
failure or uncertainty and the interval end. Later eligible requests can submit
once without account acknowledgement.

For usage/rate-limit failures, the receipt includes fresh same-account CLI quota
facts: **Weekly quota exhausted**, **Five-hour quota exhausted**, or both, with
each reported reset. A fresh cached panel avoids an extra read; missing facts
trigger one bounded read-only panel check alongside other accounts' reset checks.
Unreported, stale or conflicting facts leave the limit type explicitly unconfirmed.
A disabled five-hour pool caused by the weekly limit is not counted as separate
five-hour exhaustion. Activity, WhatsApp/email text and the image show these
details, while other accounts continue. A guard-blocked action makes clear that
no new prompt was submitted.

Use **Wake-ups → Defaults** to save a model and supported reasoning level for
Codex, Antigravity and Claude Code. Each provider saves independently on the
server, across browsers and restarts. New **Send now** and **New schedule** forms
prefill these values for all selected accounts of that provider. Change the
selection for a single action without changing its default; return to Defaults
to save a lasting change or remove it. Existing schedules and queued jobs keep
the exact choices saved with them. If a saved model/effort disappears, it remains
visible as unavailable and the action waits for an explicit replacement.

**Send now** is an explicit request for one prompt, whether the five-hour window
is active, idle or uncertain. It does not skip solely because the CLI prints a
reset clock time. It still checks fresh official account identity, the
selected model, master state and all durable duplicate/uncertainty/interval guards.
A provider can reject exhausted quota; the failure is reported and never retried.
Schedules also attempt once with active or unclear five-hour windows, but skip
when fresh weekly quota is exhausted or unavailable. Existing schedules use this
behavior too. No additional prompt is sent to retry an earlier skipped run.
A clock label around now+5h can indicate either a prospective idle window or one
started moments ago; the monitor does not treat that coincidence as proof.
Successful sends with an unclear/active window do not assume a timer restart.
Activity and receipts distinguish exhausted weekly quota from unavailable quota
and include the exhausted window's reported reset. Skipped clock labels are
marked CLI reported. Saved results retain bounded normalized preflight facts
(quota freshness, remaining percentages and window state) for diagnosis.

For immediate Codex/Claude sends, identity is checked through the official local
`account/read` / `claude auth status` interfaces instead of opening a quota panel
before sending. A healthy same-account panel under two minutes old can supply
existing reset facts; stale panels cannot. Codex rechecks identity before launch
through `account/read` as well. Schedules still collect a fresh eligibility panel,
and Antigravity retains its panel-based identity checks. CLI startup and provider
response times vary; the UI distinguishes checking, sending and reset checking
from actual failures and interrupted attempts.

The image receipt uses a compact light report layout: provider marks, account
rows, outcome labels, failure reasons and an aligned reset-time column. Times use
the configured timezone, stated once at the top, with the day/estimate beneath
each time. WhatsApp text follows collection-alert conventions: bold headings,
provider/model groups, status emojis, quoted failure reasons and readable spacing.
Large batches use a complete summary caption plus the full image, within caption
limits; email retains the full text and inline report with formatted headings.
