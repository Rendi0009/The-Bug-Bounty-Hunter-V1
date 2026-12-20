---
name: broadcom-wps-rce
description: Reference for the Broadcom WPS EAP fragment-reassembly overflow — RCE on eCos and Linux routers across many SoCs — and the AI-assisted vulnerability-research methodology used to find it.
---

# Exploiting Broadcom WiFi Across eCos and Linux

HEXACON 2026 (16–17 Oct 2026, Paris), Quentin Kaiser (@qkaiser). Slides: `~/workspace/bug-bounty-reports/learning/broadcom-wps-ecos-linux.pdf` (107 slides). Toolkit: https://github.com/qkaiser/broadcom-wps — research repos at https://github.com/ecos-wtf/ and https://ecos.wtf/.

## The bug — one parser, two bugs, many routers

A buffer overflow in the **WPS/WSC EAP fragment reassembly** code in Broadcom's WiFi stack. The same vulnerable parser exists in both the eCos firmware and the Linux port (wps_monitor / wl.ko), so one bug class gives RCE on both OSes. Primitives: arbitrary read (by modifying `next_frag_to_send`), arbitrary write (by controlling `total_received`), execution by hijacking `parse_msg` / `send_data` function pointers.

## Exploitation (eCos)

1. Calibration infoleak to leak the attacker's address relative to the WPS state object.
2. Calibrated infoleak to leak the WPS state absolute address from self-referential pointer fields.
3. Overwrite the `send_data` function pointer with the shellcode address.

## Porting across SoCs

Confirmed on BCM3380 (Netgear CG3100), BCM3383 single-eCos (Netgear CG3700), BCM3384 dual-eCos (Askey TCG3000), BCM3390 eCos+Linux (Technicolor TC7210). The same bug class spans BCM63xx (xDSL), BCM65xx, BCM68xx (xPON) — same Broadcom WPS code reused across product lines.

## Exploitation (Linux)

- All observed binaries NX, non-PIE; ARM LE 32 or MIPS BE 32; libc/uClibc is PIE.
- **ARM**: `system@PLT` is at a fixed address, so no ASLR bypass is needed — leak WPS state offsets, put `system@PLT` into `send_data`, control `$r0` through the WSC packet, trigger `send_data` → `system(r0)`.
- **MIPS**: leak the `printf` GOT entry → resolve libc base → resolve `system` → place it in `send_data` → trigger `send_data` → `system($a0)`, with the command buffer staged in the corrupted WPS state.
- The `wl` CLI can send arbitrary 802.11 frames, so stdout can be exfiltrated over the air (hex-encoded, `wl -i wlan0 actframe`) — the author calls the vuln **wormable**. RF reliability fixes: longer passive discovery (10–12 s), accept Retry-bit frames, bounded retransmission of EAPOL-Start/Identity, MAC fragmentation with four 500-byte air frames.

## Supply-chain impact

Broadcom told the author they had known about the vuln for a long time; the old WPS Monitor implementation was obsoleted in 2018 and replaced by a hostapd-based one, but OEMs kept shipping the old code. Belgium alone: ~1.5M+ affected gateways (Proximus ~850k BBOX 3, VOO legacy ~500k, Orange ~210k, Telenet unknown). Worldwide estimate: low hundreds of millions of devices. Some ISP fleets patched, some not (war-driving in Paris found unpatched Sagemcom/Sercomm boxes).

## AI-assisted vulnerability research (Section 01)

The research was done with collaborating skilled agents (Reverser, Vulnerability Researcher, Exploit Writer) over a Ghidra RPC bridge, harness Codex with GPT-5.6, **total cost €103**. Same pipeline also re-found DHCPv6 DoS, FTPLite DoS, HTTP overflows (reported 2021), WebSocket overflow (Cable Haunt), SSH unauthenticated stack overflow, UPnP response overflows. Methodologically relevant: agentic firmware auditing with a per-skill pipeline is cheap and effective — see also the `agentic-ai-offensive-cybersecurity` skill for the MCP/agent side.

## Rules — hard limits

- **This is firmware/router exploitation, NOT web bounty.** It only applies to hardware you own or that is explicitly in scope for an authorized program. Never attack ISP gateways, neighbours' routers, or any device you do not own — that is unauthorized access, not bounty hunting.
- Reproduction needs real RF hardware (Alfa WiFi adapter, UART/serial, an AP to attack) and the target firmware; it cannot be done from this VM.
- The toolkit (broadcom-wps) is for assessing your own devices. Do not use it to scan or exploit other people's networks.
