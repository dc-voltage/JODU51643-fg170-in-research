# 04 — Modem Control (`custom_at_server`), `sercomm_cli` & SSH Firewall

## 1. 5G Modem AT / QMI Architecture

- **AT Serial Port:** `/dev/smd25` (`/usr/etc/atcm_serial_port_name`); locked shell wrapper `/usr/scm_script/scm_atcli.sh` uses `flock` on `/var/lock/scm_atcli_lock` around `/usr/bin/atcli`.
- **Key Daemons:** `fibo-app-framework`, `fibo_at_client` (`/dev/at_usb0`, `/dev/at_usb1`, `/dev/mhi_pipe_32`, `/dev/mhi_pipe_56`, `/dev/gps_usbport0`, `/dev/mhi_ctrl`), `custom_at_server` / `custom_at_cli`, `sercomm_test_qmi`, `qmi_ip_multiclient`, `qmi_shutdown_modem`.
- **`custom_at_server` (`0x12c58.c`, `0x115dc.c`):**
  - Reads listener config from CML (`Device.X_RJIL_SON.Socket.Custom.{Server_IP_Source,Server_IP_Type,Server_Port,X_SC_Max_Pending_Client,X_SC_Limited_Received_Message_Size}`).
  - Multiplexes **10 client socket slots** via `pselect()`.
  - Dispatches event IDs `< 0xe` (and `99` for unknown command): queries `RRCState`, `USIM.IMSI`, `IMEI`, `ServingCell.1.{CellID,Band,RAT,TAC,PLMNID}` for `+CEVVMCMD:` / `+CEVVMEV:`.
  - Event `0xd` (`EVENT_AT_CFUN_q`) executes `/usr/sbin/sercomm_test_qmi 1` via `popen()`, parses `operating_mode=%d`, flips bit 0 (`mode ^ 1`), and returns `+CFUN: %d\r\n`.

## 2. `sercomm_cli` Command Tree (`/usr/bin/sercomm_cli`)

- **SSH / NTP / SON:** `ssh show info`, `ssh set local enable`, `ssh set local port`, `ssh set remote enable`, `ssh set remote port`, `ssh set pw`, `ntp show info`, `ntp set {enable,server,tz}`, `son statem {on|off|status|wait}`.
- **Status / Logs / Alarms:** `show`, `show current settings.`, `show oam connection status`, `show alarm [current|history|raised]`, `log show {status,system}`.
- **Diagnostics / System:** `ping`, `traceroute`, `cell`, `radio`, `vlan`, `wifi`, `upgrade`, `reboot`, `system`, `debug`, `shell`, `help`, `quit`.
- **Parent-Shell Check (`FUN_00013358`):** checks `/proc/<ppid>/cmdline` (`strncmp(..., "/bin/sh", 7)`) and `/proc/<ppid>/status` (`strstr(..., "sh")`) to detect invocation from a parent shell vs. direct restricted login shell.
- 15 decompiled functions call `SYSTEM()`/`popen()`.

## 3. SSH Firewall Rules (`/usr/lib/librc_api.so`)

Only `iptables -w` and `ip6tables -w` are used on `INPUT` / `SSH_BLOCK` (no `ebtables`).

| Function | Address | Behavior |
| --- | --- | --- |
| **`start_sshd`** | `0x18664` | Reads `LocalServiceEnable`, `RemoteServiceEnable`, `ServicePort`, checks `/data/factory_ssh`, creates `SSH_BLOCK` and appends `-A INPUT -p tcp -j SSH_BLOCK`. **Master override:** reads `Device.X_RJIL_COM_Misc.Ssh` and overwrites **both** `local` and `remote` flags with it; if `0`, aborts without starting `sshd.socket`. If `1`, runs `/bin/systemctl restart sshd.socket`. Skips iptables rules if `local_port == remote_port`; otherwise drops WAN iface on `local_port` and `bridge0` + `bridge<VLANID>` (enabled APNs `2..4`) on `remote_port`. |
| **`stop_sshd`** | `0x18ac8` | Runs `/bin/systemctl stop sshd.socket`, `/usr/bin/killall  sshd`, deletes `-D INPUT -p tcp -j SSH_BLOCK`, flushes `-F SSH_BLOCK` (IPv4 & IPv6). |
| **`update_sshd_firewall`** | `0x18b50` | Only if `LocalServiceEnable != 0 && RemoteServiceEnable == 0`, flushes `SSH_BLOCK` and appends `-A SSH_BLOCK -i <wan_if> -p tcp --dport <port> -j DROP` on both `iptables` and `ip6tables`. |
