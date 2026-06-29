# CR-V Hybrid 2025 — SunnyPilot stop-and-go fork

Experimental fork that enables **openpilot alpha longitudinal** on **Honda Bosch CANFD** cars (2023–26 CR-V / CR-V Hybrid, Accord, Pilot, etc.) so Comma can control gas/brake and do **stop-and-go in traffic**, even when Honda stock ACC does not.

## What changed

1. **`opendbc/car/honda/interface.py`** — Bosch CANFD no longer blocks alpha longitudinal.
2. **`opendbc/safety/modes/honda.h`** — Panda safety allows `ACC_CONTROL` / related TX when alpha long is on.
3. **CR-V 6G gas tuning** — softer pedal mapping for hybrid stop-and-go.

## Before you flash

- **Comma 4** + **Honda Bosch C harness** on a **2023–26 CR-V Hybrid**
- Backup: note your current SunnyPilot branch / installer URL
- **Experimental software** — you are responsible for safe driving; AEB/CMBS may be reduced when alpha long is on

## Build & install on Comma 4

### Option A — Installer (easiest)

1. Repo: https://github.com/ashikkaiser/sunnypilot-crv-long — branch **`crv-canfd-alpha-long`**
2. On the Comma 4, use the SunnyPilot custom installer with:
   - **Git URL:** `https://github.com/ashikkaiser/sunnypilot-crv-long.git`
   - **Branch:** `crv-canfd-alpha-long`

### Option B — SSH / manual on device

```bash
cd /data/openpilot
git fetch origin crv-canfd-alpha-long
git checkout crv-canfd-alpha-long
./sunnypilot/installer/custom_install.sh   # or your usual SP install path
sudo reboot
```

## After install — required settings

1. **Developer settings → Alpha Longitudinal Control** → **ON**
2. **Restart the car** (required — toggle does not apply until ignition cycle)
3. Enable **Experimental mode** if you want traffic-light / stop-sign slowing (optional)
4. Engage on a safe road and test stop-and-go at low speed first

## Expected behavior

| With alpha long OFF | With alpha long ON (after restart) |
|---|---|
| Lane center only | Lane center + openpilot gas/brake |
| Stock Honda ACC (no stop-and-go on many CR-Vs) | Should stop in traffic and resume without tapping gas |

## Known issues (report back)

- Dashboard “Brake System” / LKAS flood warnings — restart car
- `locationd unavailable` at start — recalibrate or restart
- Phantom braking — community still tuning; send logs if it happens

## Push fork to GitHub

Already published:

- **SunnyPilot:** https://github.com/ashikkaiser/sunnypilot-crv-long (branch `crv-canfd-alpha-long`)
- **opendbc patch:** https://github.com/ashikkaiser/opendbc-crv-long (branch `crv-canfd-alpha-long`)

## Safety

This disables Honda CMBS/AEB behavior when alpha longitudinal is active (same as other Bosch Hondas). Only use on roads where you can take over instantly.
