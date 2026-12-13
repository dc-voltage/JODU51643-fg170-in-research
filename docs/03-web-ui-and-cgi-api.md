# 03 — Web UI, `lighttpd` Routing & REST/CGI API

## 1. `lighttpd` Configuration (`/usr/etc/lighttpd_config/lighttpd.conf`)

- **Document root:** `/usr/www_Jio`, running as `www-data:adm`.
- **Listeners:** TCP `443` on both `[::]:443` and `0.0.0.0:443`, TLS 1.2 minimum (`/usr/etc/cert/cpe.pem`, `dh2048.pem`, `secp384r1`).
- **Headers:** `X-Frame-Options: SAMEORIGIN`.
- **Authentication:** **No `mod_auth` in `lighttpd.conf`.** All authentication is enforced inside the CGI binaries themselves (`HTTP_AUTH_TOKEN`, `QSESSIONID` cookie, or `compare_cookies`).
- **CGI Dispatch (`cgi.assign`):** `.json` → `/usr/www_Jio/sercomm_cgi` (`/usr/www_Jio/data/*.json` are 3-byte stubs); `.cgi`, `sercomm_cgi`, `sercomm_cfgupload_cgi`, `sercomm_upgrade_cgi` execute directly.
- **Aliases & File Transfer:** `/var/` → `/var/`; `*.{cfg,bz2,tgz,zip}` rewrite to `/file_transfer.cgi?$0` (including symlink `backup.cfg` → `/tmp/conf_save_sec.tgz`).

## 2. Endpoint-to-Handler Mapping

All CGI handlers under `/usr/www_Jio/` and `/usr/www_Jio/www_wlan/` are **stripped ARM 32-bit LSB PIE ELF binaries (`armhf`)**.

| URL Pattern | Handler Binary | Auth Mechanism |
| --- | --- | --- |
| `^/([a-zA-Z0-9_]*).htm(.*)$`, `/data/*.json`, `/templates/jioACSSettings.html` | `/usr/www_Jio/sercomm_cgi` (188 KB) | `QSESSIONID` cookie (`Device.X_RJIL_SON.WebService.SessionTimeout`) |
| `^(.+\.(cfg\|bz2\|tgz\|zip))$` | `/usr/www_Jio/file_transfer.cgi` (5.6 KB) | `QUERY_STRING` / `/tmp/login_time` |
| `^/esim_act=...&token=...` | `/usr/www_Jio/def_esim_act.cgi` (13.9 KB) | URL `token` |
| `^/factory_reset&token=...` | `/usr/www_Jio/def_factory_reset.cgi` (13.9 KB) | URL `token` |
| `/jiooscc/auth/login` | `/usr/www_Jio/www_wlan/login.cgi` (42.4 KB) | Issues token |
| `/jiooscc/api/{deviceInfo,cellularInfo,connectionInfo,rebootDevice,logs,noSimCellInfo,deviceConfig,sendSMS,ethStatus,triggerCDT,CDTStatus,factoryReset,throughput}` | `/usr/www_Jio/www_wlan/<name>.cgi` (42.4–46.5 KB) | `HTTP_AUTH_TOKEN` (`check_auth_token`) |
| `/stats`, `/stats/{location,extended,primary}` | `/usr/www_Jio/www_wlan/{stats,compass,extended,primary}.cgi` | *(unverified statically)* |
| `/oneclick/{upgrade,dev_stats,upgrade_stats}` | `/usr/www_Jio/www_wlan/oneclick_*.cgi` | *(unverified statically)* |
| `/cgi-bin/app/{esim*,installer*,account/auth}` | `/usr/www_Jio/www_wlan/esim_manager_jio_lpa.cgi` (79.9 KB) | `compare_cookies` |

## 3. Data & IPC Flow

- All `www_wlan/*.cgi` handlers link `libcml_api.so`, `libscqmi.so`, `libqmi.so.1`, `libscpe.so`, `libjson.so`, and `libLPA_SDK.so`.
- `libcml_api.so` communicates with `sercomm_cml` over Unix domain socket **`/var/run/cml_service.sock`**.
- `www_wlan/*.cgi` do **not** call `scm_atcli.sh` or `sercomm_test_qmi` directly; `sercomm_cgi` does invoke `/usr/sbin/sercomm_test_qmi` (`1`, `17`, `24 8`).

## 4. Token Lifecycle (`login.cgi` & `cellularInfo.cgi`)

Stored in `/tmp/restful_login_token` as a fixed **260-byte (`0x104`)** binary record (single active session globally):

| Offset | Size | Field | Details |
| --- | --- | --- | --- |
| `0x000` | 128 B | `auth_token` | `base64_encode()` of two `rand()` values seeded with `srand(time(NULL))` (`login.cgi` `0x1249c`) |
| `0x080` | 128 B | `client_ip` | `getenv("REMOTE_ADDR")` at login time |
| `0x100` | 4 B | `last_active` | `time_t` updated on each valid request |

- **Validation (`cellularInfo.cgi` `0x125cc`):** checks file exists → sliding timeout `now - last_active < 0x12d` (**≤ 300 s / 5 min**, else `unlink`) → updates `last_active` → checks `REMOTE_ADDR == stored_ip` → checks `HTTP_AUTH_TOKEN == stored_token`.
- **Request Parser (`0x12c2c`):** enforces `POST`, reads `CONTENT_LENGTH` bytes from `stdin`.
- **HTTP Status Mapping (`0x12040`):** `400` (`Invalid username or password` / `Invalid request`), `401` (`Invalid token or token expired`), `403`, `429`, `501`, `503`.

## 5. `cellularInfo.cgi` JSON Schemas & TR-181 Mapping

### `gen_neighbor_cell_info` (`0x12830.c`)

Queries `Device.X_RJIL_CPE.Status.NeighborCell.{Intra,Inter}.%d.*`:
- `physicalCellId` ← `PCI`
- `nr-rsrp` ← `RSRP`
- `nr-rsrq` ← `RSRQ`
- `band` ← `Band`
- `arfcn` ← `ARFCN_DL`
- Hardcoded `""`: `cellname`, `signalStrength`, `nr-sinr`, `bandwidth`, `bler`.

### `encode_response_stats_connection_info` (`0x1542c.c`)

- `internetConnectionStatus` ← `Device.X_RJIL_CPE.Status.Step`
- `wanIPs[]` (loop `1..Device.Cellular.AccessPointNumberOfEntries`):
  - `ipv4Address` ← `Device.Cellular.AccessPoint.%d.X_RJIL_PDP_IPAddress`
  - `ipv6Address` ← `Device.Cellular.AccessPoint.%d.X_RJIL_PDP_IPv6Address`
  - `gateway` ← `Device.Cellular.AccessPoint.%d.X_RJIL_PDP_Gateway_IPAddress`
  - `subnetMask` ← `Device.IP.Interface.%d.IPv4Address.%d.SubnetMask` (index `i+9, 1`)
  - `primaryDNS` ← `Device.Cellular.AccessPoint.%d.X_RJIL_PDP_DNS_IPAddress`
- `connectionDuration` ← `sysinfo().uptime - atoi(/tmp/register_time)`
- `lastSuccessfulACSConnectionTime` ← `Device.ManagementServer.X_RJIL_SuccessfulConnTime`
