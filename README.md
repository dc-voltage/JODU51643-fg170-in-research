# JODU51643 (FG170-IN) Firmware Architecture & Read-Only Research

> **IMPORTANT DISCLAIMER**
>
> This repository and its linked content are strictly for educational and research purposes. We do not support, promote, or encourage any illegal activities or Terms of Service violations. Modifying your ODU/IDU devices or firmware carries inherent risks, including voiding your warranty or permanently bricking your device. Proceed entirely at your own risk. The devices used for this research were obtained from the second-hand/scrap market and are not associated with any active official ISP subscription. We strongly discourage anyone from retaining or modifying equipment that is still under an active service agreement.

Read-only static analysis and architectural documentation for **Sercomm / Fibocom FG170-IN (`JODU51643_REL_31_00_00_S`)**, built on Qualcomm `sdxlemur` (`BOOT.MXF.1.1.1-00217-Olympic-2_1`).

> **Scope & Safety Notice:** This repository contains **only sanitized technical documentation** produced via read-only static analysis. Proprietary firmware binaries (`.ffw`, `.ubi`, `.zip`), extracted root filesystem contents, device backups (`.sec`, `.cfg`), certificates, and credentials are intentionally excluded via `.gitignore`.

## Target Summary

| Property | Value |
| --- | --- |
| **Firmware Package** | `JODU51643_REL_31_00_00_S.ffw` |
| **SHA-256** | `b2f5f4c5d510379a842c05da5c0ddfb1036f63763ff74616f8b451c294414b67` |
| **Build Metadata** | `JODU51643_REL_31_00_00_S_2411041041.zip`, version `31_00_00`, type `Full` |
| **Platform / Target** | `sdxlemur` (`sdxlemur-qti-distro-nogplv3-perf`) |
| **Build Prop Release** | `t_JODU51643_30_00_00_S-1-gfb5c63036` |
| **Bootloader Versions** | `XBL_VERSION=BOOT.MXF.1.1.1-00217-Olympic-2_1`, `ABL_VERSION=0003` |
| **Model / OUI** | `O322Q` / `00C002` (Sercomm) |
| **Partition Scheme** | Non-A/B (`NR`) — no dual-slot fallback |

## Documentation Index

1. [01-container-and-partitions.md](docs/01-container-and-partitions.md) — `.ffw` / `.sec` `sErCoMm!` wrapper header, partition map, UBI geometry, update dispatch (`sc_fw_upg.sh`, `fbc_fw_upg.sh`), and anti-brick boundaries.
2. [02-system-and-services.md](docs/02-system-and-services.md) — systemd init flow, `fibo_telnet`/`fibo_ftp` unit state, TR-181 `default.xml` schema (`SSH`, `Console`, `Telnet`, `USBDebugging`, `InterfaceMap`), `nonson_service` dispatch (`sercomm_cml` → `sercomm_son` → `rc` / `librc_api.so`).
3. [03-web-ui-and-cgi-api.md](docs/03-web-ui-and-cgi-api.md) — `lighttpd` TLS/rewrite routing, full endpoint-to-handler mapping table, `/jiooscc/api/*` token lifecycle (`/tmp/restful_login_token`), error codes, and TR-181 parameter mappings.
4. [04-cli-firewall-and-modem.md](docs/04-cli-firewall-and-modem.md) — `custom_at_server` socket/event architecture, `sercomm_cli` command tree & parent-shell check, and `librc_api.so` `start_sshd`/`stop_sshd`/`update_sshd_firewall` `iptables`/`ip6tables` rules.
5. [05-tr069-cwmp-and-tls.md](docs/05-tr069-cwmp-and-tls.md) — `Device.ManagementServer.*` parameter permissions, `sercomm_cwmp` libcurl TLS verification paths, CA/mTLS file paths, and runtime certificate provisioning.
6. [06-evidence-ledger.md](docs/06-evidence-ledger.md) — Artifact SHA-256 checksums and analysis reference ledger.

## Anti-Brick Reminder

This device uses a **non-A/B (`NR`)** partition layout with `SecBootCertHash` present. Never flash `sbl`, `xbl_config`, `abl`, `uefi`, `modem`, `efs2bak`, or `/fibonv` without verified stock backups and confirmed PEB/LEB alignment (`PEB=262144 B`, `LEB=253952 B`, `Min I/O=4096 B`).
