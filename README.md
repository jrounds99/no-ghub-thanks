# No G HUB Mouse Tray

<img src="assets/app.png" width="96" align="right" alt="">

> Logitech G HUB is annoying. I wanted some of the features but none of the bloatware. Created and tested for the G502 X.
> Non-intrusive system tray app, very simple and lightweight. Stats if you want them!
>
> — jrounds99

## What it is

`no-ghub-thanks` is a single small Windows exe that sits in the system tray and replaces Logitech G HUB for the things that actually matter day to day. It talks to the mouse directly; once it's running you can uninstall G HUB entirely: no background services, no updater, no account, no telemetry.

What you get:

- **Battery % in the system tray**, with a low-battery toast.
- **Lighting control** — a master on/off switch that sticks across reboots, sleep/wake and cable swaps, plus lighting profiles (static, pulse, color cycle, battery-level color).
- **Click counter** (optional, off by default) with a stats page: all-time odometer, daily / weekly / monthly charts, averages, best day, streaks, per-button split, time-of-day and some deeply unnecessary facts.

- **A clean panel** (left-click the tray icon) that follows your Windows light/dark mode and accent color.
- **Color and effect picker** with live preview on the mouse; save your own lighting profiles.
- **Battery saver**: turn the lighting off below a battery level you choose.
- **Always in the tray**: keeps the icon out of the overflow (^) menu.
- **Updates**: checks this repo daily; one click (or fully automatic) to update, verified by SHA-256.
- **Mouse settings** (the G HUB stuff that lives in the mouse): DPI levels, default and sniper DPI, report rate, button remapping, G-shift layer, onboard profiles, onboard lighting.

What it deliberately doesn't do: macro recording, per-game profile switching, cloud sync, firmware updates, or anything else that needs a resident service. Existing macros on the mouse are preserved untouched.

### Compatibility

Built and tested on a **G502 X PLUS**, over both the LIGHTSPEED receiver and the USB cable. It should also work with other Logitech HID++ 2.0 mice:

- Mice with `UNIFIED_BATTERY (0x1004)` and `RGB_EFFECTS (0x8071)` get both battery and lighting.
- **G502 LIGHTSPEED** (the original 2019 wireless G502) and other mice of that generation: battery from `BATTERY_VOLTAGE (0x1001)`, with the percentage estimated from the cell voltage, and lighting through `COLOR_LED_EFFECTS (0x8070)` on every zone (logo + DPI indicator). The Mouse page works on them too; button names come from the mouse's factory profile.
- Mice without RGB still get the battery icon.

Windows 10/11 only (needs WebView2, which ships with Windows 11).

## Install

1. Download `no-ghub-thanks.exe` from the newest **v** release on the [Releases](../../releases/latest) page. (The `latest` pre-release is a rolling test build of `main`.)
2. Uninstall G HUB.
3. Disable the **Logitech LampArray Service** (ships with the device driver, survives the G HUB uninstall, and fights over the LEDs). Admin PowerShell:
   ```powershell
   Start-Process powershell -Verb RunAs -ArgumentList '-NoProfile -Command "Get-Service logi_lamparray* | Stop-Service -Force -PassThru | Set-Service -StartupType Disabled"'
   ```
   The app warns you if it ever comes back.
4. Run the exe. Left-click the tray icon for the panel, right-click for the menu. Tick **Start with Windows**.

## Using it

- **Tray icon**: battery % with a level bar. Blue bar = charging. `--` = mouse asleep or not found. Hover for details.
- **Panel** (left-click): battery, lighting switch, profile chips, brightness, Start with Windows. Follows your Windows light/dark mode and accent color.
- **Lighting off** means off: it's re-applied every time the mouse connects or wakes, because the mouse falls back to its onboard lighting on every power cycle.

## Mouse settings

Panel → **Mouse settings ›** (or right-click the tray icon). Everything here is written to the mouse's own onboard memory, so it works on any PC and before Windows starts, with no software running.

- **Profiles** — up to 5 onboard slots: enable/disable, choose which is active.
- **Report rate** — 125 / 250 / 500 / 1000 Hz.
- **DPI** — five levels (100–25,600), which one is the default, and which one the sniper (DPI-shift) button drops to.
- **Buttons** — all 11 buttons plus wheel scroll up/down: mouse buttons, keyboard shortcuts (click the box and press the keys), media/app keys, DPI and profile functions, G-shift, or disabled.
- **G-shift** — a second set of actions used while a button set to *G-shift* is held.
- **Onboard lighting** — what the mouse shows when this app isn't running: off, static, pulse, cycle, or the Logitech default.

Safety: before every save the current onboard memory is backed up to `%APPDATA%\no-ghub-thanks\backups`, each written sector is read back and verified, and **Restore backup…** writes any backup back. Only the fields you change are touched; everything else (including macros) is kept byte-for-byte. Supports the G502 X family's profile format; other mice get the tray features without this page.

## Settings (panel)

| Setting | What it does |
|---|---|
| Battery saver | Lighting off at or below the chosen % while discharging; back on when charging. |
| Low battery alert | Windows notification at the chosen %. |
| Tray icon | Battery % (with a level bar) or the app's own icon. Battery is always in the tooltip and panel. |
| Start with Windows | Launches straight to the tray at sign-in. |
| Always show in tray | Sets Windows 11's per-app "show in taskbar" toggle for this app so the icon stays visible. Same switch as Settings → Personalization → Taskbar → Other system tray icons. |
| Install updates automatically | Otherwise you get a notification and an **Update now** button. |

## Versions and updates

Versions follow `MAJOR.MINOR.PATCH`, starting at **1.0.0**; the panel footer shows the one you're running. Each release is a `vX.Y.Z` tag with its exe attached.

The app checks for a newer version release once a day (and on **Check for updates**); the rolling test build is never offered. Updating downloads the new exe with Windows' built-in `curl.exe`, verifies it against the release's `.sha256`, swaps it in place and restarts. Settings and click stats live in `%APPDATA%\no-ghub-thanks`, separate from the exe, so updates never touch them. Click stats are saved every 15 seconds and on exit, a safety copy (`clicks.backup.json`) is made at every launch, and a damaged file is set aside rather than overwritten. Documentation-only commits don't produce a new build, so they never trigger an update.

## Click counter

Turn on **Click counter** in the panel (or **Count clicks** in the tray menu). Clicks are read from Windows Raw Input — the same events every app receives — so there is no extra traffic to the mouse and nothing is added to the input path. Counted: left, right, middle, back, forward, wheel notches. The mouse's DPI and G-shift buttons are handled inside the mouse and never reach Windows, so they aren't counted.

Stats live in `%APPDATA%\no-ghub-thanks\clicks.json` (one row per day). They never leave the PC. **Reset stats** is at the bottom of the stats page.

## Custom name

Task Manager shows the name baked into the exe — **No G HUB Mouse Tray** by default. To build one with your own name:

- **GitHub:** Actions → **build** → **Run workflow** → type a *Display name* → download the exe from the run's artifacts.
- **Locally:** `$env:APP_DISPLAY_NAME = "Mouse Buddy"; cargo build --release`

## Profiles

Edit via **Edit profiles** (opens `%APPDATA%\no-ghub-thanks\config.json` in Notepad). Changes apply within a few seconds of saving.

```json
{
  "lighting_enabled": true,
  "active_profile": "Blue pulse",
  "brightness": 80,
  "low_battery_alert": 15,
  "profiles": [
    { "name": "Blue pulse", "effect": "breathe", "color": "#0040FF", "period_ms": 3000 },
    { "name": "Rainbow",    "effect": "cycle",   "period_ms": 6000 },
    { "name": "Amber",      "effect": "static",  "color": "#FFB000" },
    { "name": "Battery",    "effect": "battery" }
  ]
}
```

| effect    | uses                | notes                                              |
|-----------|---------------------|----------------------------------------------------|
| `off`     | —                   | LEDs dark                                          |
| `static`  | `color`             | solid color                                        |
| `breathe` | `color`, `period_ms`| pulse                                              |
| `cycle`   | `period_ms`         | hue rotation                                       |
| `battery` | —                   | green ≥50%, amber ≥20%, red below; pulses green while charging |

`low_battery_alert`: toast at this % while discharging (`0` disables).

## How it works

Windows splits the receiver's vendor interface into short (`0x10`) and long (`0x11`) report collections; the app sends HID++ 2.0 requests on the long one and listens for receiver link notifications (`0x41`) on the short one.

On connect or wake it:

1. Resolves feature indices (`0x1004` or `0x1001` battery, `0x8071` or `0x8070` lighting, `0x8100` onboard profiles).
2. Puts the mouse in onboard mode so DPI and buttons come from the mouse's own profile.
3. Claims the LED pipeline from firmware (`RGB_EFFECTS` SetSWControl; `0x8070` mice need no claim).
4. Sets the effect on each cluster/zone, looked up by effect id from the mouse's own effect table.

Battery comes from `UNIFIED_BATTERY` / `BATTERY_VOLTAGE` events plus a 60 s poll.

Protocol details cross-checked against [Solaar](https://github.com/pwr-Solaar/Solaar)'s documentation of the G502 X PLUS. No Solaar code is included.

## Build

```
cargo build --release
```

Windows, Rust stable, MSVC toolchain. The UI is a small HTML page rendered by WebView2 (preinstalled on Windows 11).

## Roadmap

- Onboard profiles: DPI levels and button remapping, written to the mouse's flash (with an automatic backup of all profiles before the first write).

## License

MIT
