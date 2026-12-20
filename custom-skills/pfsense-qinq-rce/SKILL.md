---
name: pfsense-qinq-rce
description: Reference for the pfSense CE 2.9.0-DEVELOPMENT QinQ parent-interface RCE — unescaped vlanif interpolated into ifconfig via PHP exec (CWE-78, CVSS 8.8), with a loopback-only lab and PoC.
---

# pfSense QinQ parent-if RCE (Abraxas Labs)

Repo: https://github.com/abraxas/pfsense-qinq-parent-if (AGPL-3.0, created 13 Oct 2026). Write-up: https://abraxaslabs.tech/research/pfsense-qinq-parent-if (published/updated 13 Oct 2026, disclosure status public, vendor Netgate, tags 0-day/pfsense/qinq/rce/cwe-78). Local copy: `~/workspace/bug-bounty-reports/pfsense-qinq-parent-if/` (556 KB). Red-flag check 6 Dec 2026: CLEAN — the PoC only talks to the target you point it at; the only external URLs are the author's own site/GitHub/X in the banner; no exfiltration, no C2, no hardcoded credentials. The script header states RESEARCH / EDUCATIONAL USE ONLY with explicit written permission required.

## The researcher's method (worth stealing)

- **Target selection**: a large FreeBSD firewall with a PHP WebGUI. The key insight: "the admin already has root" is true for Diagnostics: Command, but NOT for a limited GUI user granted a single page — privilege boundaries inside the admin UI are the attack surface. Only Critical/High, remote preferred; Medium stays on the floor unless it chains.
- **Pinning**: public GitHub has no `RELENG_2_8_x` / `RELENG_2_9_0`; tags stop at v2.5.2; latest public RELENG is `RELENG_2_7_2`. Actual latest stable CE is 2.9.0-RELEASE (2026-08-20) but its PHP is not on public GitHub — so the pin is public master `9363ac5` (2026-03-31, `src/etc/version` = 2.9.0-DEVELOPMENT). Any leftover matching a public SA was dropped even when the fix landed after the pin commit.
- **Skip list (half the hunt)**: Netgate's 2026 advisories SA-26_01…SA-26_22 were checked first — e.g. SA-26_01 `isvalidpid`, SA-26_06 proxyuser/proxypass CRLF, SA-26_07 OpenVPN `dns_domain`/`netbios_scope`, SA-26_18 dashboard widget LFI, SA-26_20 Kea custom JSON, SA-26_22 / **CVE-2026-92182** xmlrpc LDAP/RADIUS uid skip (still in this tree, affects CE ≤ 2.9.0 — public, skipped). The rest of SA-26_02…21 is XSS/info-disclosure.
- **Coverage**: 20 surfaces split (cmd injection, xmlrpc/HA, auth/CSRF/priv, captive portal, widgets/LFI, SSRF, config restore, OpenVPN/IPsec, DHCP/Kea, diag pages, packages/wizard, DynDNS/ACB, include path, remote-auth siblings, users/certs, filter/NAT/alias/shaper/VIP, interfaces/status, DNS/NTP/SNMP, webserver/rc, SA siblings). The dedicated cmd-injection hunt returned NONE and walked past QinQ — the **interfaces hunt** found it. Five leftovers total: QinQ parent-if plus OpenVPN wizard, CARP VHID, limiter `number`, IPsec `login_banner`.

## The vulnerability

- **Class**: RCE (OS command injection), **CWE-78**, **CVSS 8.8 High** (`CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H`). **No CVE yet.**
- **Product**: pfSense CE `2.9.0-DEVELOPMENT` (pinned commit `9363ac5b8651a1c7a333180425ce7719070f95f9`), QinQ edit page (`interfaces_qinq_edit.php`).
- **Root cause**: QinQ edit stores a parent interface name with **no `does_interface_exist` check** — VLAN edit already rejects a parent that is not a live interface (`if (!does_interface_exist($_POST['if'])) { $input_errors[] = ... }`). QinQ save copies `$_POST['if']` straight into config (`$qinqentry['if'] = $_POST['if']`). `Form_Select` does not re-validate POST. Create calls `interface_qinq_configure`, which returns early when the parent does not exist, and then **always** `write_config`. `vlan_interface()` builds `{if}.{tag}` when the tag is 1–4094; editing a row forbids changing `if`/`tag` but allows member add/remove. Member add/remove then interpolates the stored `vlanif` into **unescaped `ifconfig`**; PHP `exec` is `/bin/sh -c`, and WebGUI PHP-FPM runs as **root**. Privilege needed is `page-interfaces-qinq-edit`, not Diagnostics: Command.
- **Exact sinks**: member-add qinq2 create — `exec("/sbin/ifconfig vlan create vlandev {$if} vlan {$tag} name {$vlanif}")` (`interfaces.inc:620`), with an `IF_NAMESIZE` (15) length check before it; member-delete — `exec("/sbin/ifconfig {$parent}.{$tag} destroy")` (`interfaces_qinq_edit.php:212`), with **no** length check. List-page QinQ delete requires `does_interface_exist($vlanif)`, so a never-created fake parent is blocked there.

## Attack paths (lab-proven)

1. POST QinQ create with a parent that is not a live iface, then POST edit adding a member → `interface_qinq2_configure` `exec` `ifconfig vlan create ...` (`interfaces.inc:620`) → root shell. Lab witness: member-add qinq2 wrote `member-sink=yes`.
2. Same stored `vlanif`, POST edit removing a member → `exec("/sbin/ifconfig {$parent}.{$tag} destroy")` (`interfaces_qinq_edit.php:212`) → same root `exec`. Destroy has no `IF_NAMESIZE` cap.
3. (Inferred, not lab-proven) Root shell → host filesystem recon (`config.xml`, keys, other tenants); root shell or broken `ifconfig` → create/destroy vlan devices, data plane in play. This page does not print `exec` output.

**Requires**: WebGUI session with `page-interfaces-qinq-edit` + CSRF token + two POSTs (create, then member edit). Default admin has the page; a limited user can be granted only this page.

## What stays closed (lab-verified)

- VLAN parent existence check → `vlan-rejected=yes`.
- QinQ create-only with missing parent → stores config, no exec (`create-no-exec=yes`).
- qinq2 name length 16 → `if-namesize-block=yes` before exec.
- Unauth / CSRF without token → `guiconfig` + CSRF-magic.
- GIF/GRE name regex, LAGG members `does_interface_exist` + `escapeshellarg` (other pages fine).
- QinQ list delete of a never-created parent → `does_interface_exist($vlanif)`.
- Diagnostics: Command stays closed unless also granted. Historical class is CVE-2023-42326 (GIF/GRE) — different page.

## Lab (loopback only)

```
cd lab && ./run.sh
```

Loopback `127.0.0.1:18810`, compose project `pfsense-qinq-parent-if`, image `pfsense-qinq-parent-if:2.9.0-dev`. The lab is a PHP 8.3 gadget of the pinned `vlan_interface` / `interface_qinq_configure` / member `exec` lines, with PATH stubs for `ifconfig` and `w` so the oracle is a witness file, not host ifconfig — it reproduces the vulnerable code paths, not a full pfSense. CONTROL: VLAN edit rejects the parent; QinQ create-only stores config and returns (`called with invalid if`), no exec; IF_NAMESIZE len 16 logs `interface name too big` and returns before exec. TRIGGER: member-delete destroy (no length cap) and member-add qinq2 (len 8) both wrote the witness via `/bin/sh -c`. Success line: `SUCCESS PFSENSE-QINQ-PARENT-IF vlan-rejected=yes create-no-exec=yes member-sink=yes if-namesize-block=yes PFSENSE-QINQ-PARENT-IF-WITNESS`.

## The fix

QinQ edit: reject a parent that is not a live interface (same as VLAN edit). `escapeshellarg` the stored `vlanif` before every `ifconfig`. Cap member-delete destroy the same way `interface_qinq2_configure` caps `IF_NAMESIZE`.

## Rules — hard limits

- **Research/educational reference only.** The PoC header requires explicit written permission from both the repo host and the target owner. Never run it against a pfSense instance you do not own or that is not explicitly in scope for an authorized program.
- The affected version is a **development** build (2.9.0-DEVELOPMENT), not a released stable version — check the target's actual version before assuming it applies.
- The general lesson transfers: any admin UI that stores a name/identifier without validating it against live objects, then interpolates it into a shell command, is a command-injection candidate — look for the same pattern (missing existence check + unescaped interpolation + privileged exec) in other firmware/admin panels.
