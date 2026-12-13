# 02 — System Init, Systemd Units & `nonson_service` Dispatch

## 1. Boot & Init Architecture

The rootfs uses **systemd** plus `/etc/initscripts/` and `/usr/scm_script/` (no OpenWrt UCI `/etc/config`, no `/etc/rc.local`, no `/etc/fstab`; `/etc/init.d/` holds only `conntrackd`, `conntrack-failover`, `ebtables`).

- `scinit.service`: loads `r8168`, runs `/usr/scm_script/sc_init.sh` (links `/persist/oem` → `/fibonv/manufacture`, starts `smart_lfsd`, runs `device_data_check.sh`, `rc pre_init`).
- `scinit_post.service`: runs `/usr/scm_script/sc_start.sh` (sends `at+cfun=1` via `scm_atcli.sh`, syncs `jio_heartbeat` / `jio_lpa` configs, checks graceful FOTA flag, runs `rc init`, `rc dcapp start`, `rc heartbeat start`, `sercomm_qcaLogMonitor`, `sercomm_cmlx_mate`).
- `multi-user.target.wants/` enables 11 units: `busybox-syslog.service`, `enable_autosleep.service`, `qseecomd.service`, `r8125.service`, `remote-fs.target`, `rngd.service`, `scinit_post.service`, `scinit.service`, `sfsconfig.service`, `thermal-engine.service`, `time_serviced.service`.

## 2. Remote Access Services & Unit State

| Unit | Enabled in `multi-user.target.wants/`? | `Condition*` Gates | `ExecStart` |
| --- | --- | --- | --- |
| `/etc/systemd/system/fibo_telnet.service` | **No** | None (`After=fibo_app_plat_done.service`) | `/usr/sbin/telnetd` |
| `/etc/systemd/system/fibo_ftp.service` | **No** | None (`After=fibo_app_plat_done.service`) | `/usr/bin/udpsvd -vE 0 69 tftpd -c /tmp` |

- `Dropbear` is **not installed**. OpenSSH (`sshd`, `ssh`, `ssh-keygen`, `scp.openssh`) and BusyBox `telnetd` are present.
- `/lib/systemd/system/` contains `sshd.socket`, `sshd@.service`, `sshdgenkeys.service` (`98-openssh-sshd.preset`), and `tftp_server.service` (symlinked in `sysinit.target.wants/`).
- `/usr/scm_script/device_data_check.sh` (lines 81–104) starts `/usr/sbin/telnetd -l /bin/sh` only when factory tool `$AUTO_PG_TOOL` exists.

## 3. TR-181 Default Schema (`/usr/etc/default.xml`)

*(Password values redacted.)*

| TR-181 Parameter Path | Type | Default | `writable` | `hidden` | `nonson_service` |
| --- | --- | --- | --- | --- | --- |
| `Device.X_RJIL_SON.SSH.LocalServiceEnable` | `boolean` | `0` | `1` | — | parent `sshd` |
| `Device.X_RJIL_SON.SSH.RemoteServiceEnable` | `boolean` | `0` | `1` | — | parent `sshd` |
| `Device.X_RJIL_SON.SSH.ServicePort` | `unsignedInt` | `22` | `1` | — | — |
| `Device.X_RJIL_SON.SSH.Username` | `string` | `"root"` | `0` | — | `sshd_user` |
| `Device.X_RJIL_SON.SSH.Password` | `string` | `<REDACTED>` | `0` | `1` | — |
| `Device.X_RJIL_SON.Console.Enable` | `boolean` | `0` | `1` | — | — |
| `Device.X_RJIL_SON.Console.Password` | `string` | `<REDACTED>` | `1` | — | — |
| `Device.X_RJIL_SON.USBDebugging.Enable` | `boolean` | `0` | `1` | — | `usb_debugging` |
| `Device.X_RJIL_SON.USBDebugging.Type` | `string` | `"DIAG"` | `1` | — | `usb_debugging` |
| `Device.X_RJIL_COM_Misc.Telnet` | `boolean` | `0` | `1` | `1` | *(none)* |
| `Device.X_RJIL_COM_Misc.Ssh` | `boolean` | `0` | `1` | `1` | `sshd` |
| `Device.X_RJIL_SON.InterfaceMap.cwmp` | `string` | `"PDN1"` | `1` | — | enum `PDN1..PDN8` |
| `Device.X_RJIL_SON.InterfaceMap.{ssh,https,ntp,fntp}` | `string` | `"PDN1"` | `1` | — | enum `PDN1..PDN8` |

## 4. `nonson_service` Dispatch Chain

Five binaries reference `nonson_service`, `usb_debugging`, or `sshd_user`:
`sercomm_cml`, `sercomm_son`, `rc`, `librc_api.so`, `cml_client`.

```text
/usr/etc/default.xml (nonson_service="<name>")
    └── sercomm_cml (parses attribute on parameter change)
            └── sercomm_son (usb_debugging_handler @ 0x1b8c0, sshd_user_handler)
                    └── librc_api.so (also invoked by rc init @ 0x14214)
                            ├── start_sshd / stop_sshd -> systemctl restart|stop sshd.socket + iptables/ip6tables SSH_BLOCK
                            ├── start_usb_debugging -> /usr/scm_script/usb_enumerate.sh (rebind a600000.dwc3 UDC on QCOM_FBC)
                            └── sshd_user -> updates /tmp/passwd shell to /usr/bin/sercomm_cli
```

Related initscripts:
- `/etc/initscripts/fibo_start_usb`: checks `/sys/module/usb_f_fs/parameters/fibo_{diag,adb}_ffs_ready`.
- `/etc/initscripts/pcie-diag`: runs `/usr/bin/test_diag -p 7` in PCIe diag mode.
