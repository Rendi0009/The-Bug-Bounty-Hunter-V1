---
name: muse-gadget-sdk-reference
description: Reference for facebookincubator/muse-gadget-sdk — open-source Muse gadget SDKs (ESP32, Linux/Raspberry Pi, Zephyr push-to-talk BLE), protocols, web flasher, and 65 device-integration skills. Use when user asks about building/pairing Muse gadgets or hardware integrations.
---

# Muse Gadget SDK (reference adaptation)

Source: github.com/facebookincubator/muse-gadget-sdk, commit 6a1630e (11 Dec 2026), Apache-2.0 (third-party files keep upstream licenses; Jollybot avatar not covered). Adapted summary only — upstream code/scripts not copied or run.

## What it is
Open-source DIY Muse gadgets: program off-the-shelf ESP32 boards, a Raspberry Pi/Linux box, or a Seeed XIAO nRF54L15 Sense (Zephyr, push-to-talk BLE, works offline) and connect Muse to displays, buttons, sensors, actuators, audio in/out.
- esp32/ — ESP32 Device SDK (screens, audio, sensors); prebuilt firmware via web flasher in Chrome/Edge desktop, no ESP-IDF needed.
- linux/ — Linux Device SDK (Pi as gadget, custom commands, sysadmin/Home Assistant).
- zephyr/ — Zephyr push-to-talk BLE gadget for XIAO nRF54L15 Sense; other boards need a port.
- protocols/ — wire contracts: mgcommands.h (musegadgets BLE GATT, commands, PTT, audio/video/UI streams, token proof, device session), DEVICE.md (self-description), VIDEO.md, UI.md, PIXEL_AVATAR.md, ERROR_REPORT.md, test vectors.
- skills/ — 65 gadget-* integration skills (Hue, Sonos, Tesla, Tuya, Shelly, Roborock, cameras, TVs, printers, etc.) + CATALOG.md.
- android/ios musegadgetstest — stream phone camera/clip to ESP32 screen over Wi-Fi (H.264/VP8, 30fps round 466px).
- xplat/ — shared C codecs + device session library. Each SDK dir has README + AGENTS.md.

## Pairing model
- Every gadget needs an SDK token from gadgets.muse.ai/settings/sdk-tokens; review Gadget SDK Terms first.
- ESP32/Linux pair via Muse app Settings > Devices; enable "Allow community devices" under Developer mode; devices prefixed "MuseGadget".
- Zephyr / BLE-audio ESP32 talk over musegadgets BLE protocol; token pair via Muse Link BLE setup with physical button press.

## Guardrails (ours)
- Reference-only until user explicitly wants a gadget build. Flashing firmware, pairing, enabling community devices/developer mode, and creating SDK tokens are explicit-instruction-only — bricked boards/voided warranties are real risks the README itself warns about.
- SDK token is a credential: never print, paste in chat, or commit it; store only via approved secure flow.
- Hardware purchases are money decisions — user decides; free-only rule applies.
- Camera/mic gadgets (phone streaming, PTT, wake word): only user's own devices/spaces, explicit consent framing; never point at others.
- Device-integration skills that touch cloud accounts (Tesla, Tuya cloud, VeSync, UniFi, etc.): credentials stay in secure flows, read-only first, confirm before actuating locks/garages/vehicles.
- Do not run upstream build/flash/test scripts without vetting that specific path first.
