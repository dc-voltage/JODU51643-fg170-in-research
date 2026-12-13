# 05 — TR-069 (`sercomm_cwmp`), Interface Binding & TLS Verification

## 1. `Device.ManagementServer.*` Permissions (`/usr/etc/default.xml`)

*(Password values redacted.)*

| Parameter | Type | Default | `writable` | Notes |
| --- | --- | --- | --- | --- |
| `EnableCWMP` | `boolean` | `1` | `1` | Enabled by default |
| `URL` | `string` | `""` | **`1`** | **Not schema-locked**; `strMaxLen="256"`, `cwmpevent="bootstrap"` |
| `Username` / `Password` | `string` | `""` / `<REDACTED>` | `1` | Writable |
| `PeriodicInformEnable` | `boolean` | `1` | `1` | `PeriodicInformInterval=60` |
| `ConnectionRequestURL` | `string` | `""` | `0` | Read-only, `forcedInform="true"` |
| `X_RJIL_ConnectionRequestPort` | `unsignedInt` | `3479` | `1` | — |
| `X_SC_HttpsWithoutCA` | `boolean` | **`1`** | `1` | `hidden="1"`; fallback TLS verification toggle |
| `X_SC_WANIPType` | `string` | `"Auto"` | `1` | `Auto,IP4,IP6` |
| `X_RIJIL_SetGracefulUpgrade` | `boolean` | `0` | `1` | Checked by `sc_start.sh` |

- **TR-369 / USP:** No `obuspa` / `usp` / `tr369` binaries or configs found in `/etc` or `/usr`.

## 2. Interface Binding

- `Device.ManagementServer.*` has **no** `BoundIfName` / `X_SC_BoundIfName`.
- `Device.X_RJIL_SON.InterfaceMap.cwmp` defaults to **`"PDN1"`** (`writable="1"`, allowed enumeration **`PDN1..PDN8`** — no LAN/`bridge0` value).

## 3. libcurl TLS Configuration (`sercomm_cwmp`)

| Function | Role | `CURLOPT_SSL_VERIFYPEER` (`0x40`) | `CURLOPT_SSL_VERIFYHOST` (`0x51`) | Cert / CA Paths |
| --- | --- | --- | --- | --- |
| **`FUN_0001ae40`** | Main ACS session | Starts `1`; set to `0` if `/tmp/cert/CA.pem` missing/empty and `X_SC_HttpsWithoutCA == 1` (fallback `1`) | **Always `0`** | CA: `/tmp/cert/CA.pem`; mTLS: `/etc/Client.pem` (+ `/etc/ClientPassword`) |
| **`FUN_0001ede4`** | Secondary HTTP helper | **Always `0`** | **Always `0`** | None |
| **`FUN_0001f0e2`** | File transfer / DLS | Starts `1`; set to `0` if `/tmp/dls_ca.crt` missing/empty | **`2`** | CA: `/tmp/dls_ca.crt` |

None of these three paths reference `/usr/etc/cert/`.

## 4. Runtime Certificate Provisioning

- `/usr/scm_script/` and `/etc/initscripts/`: **no** references to `/tmp/cert/CA.pem`, `/tmp/dls_ca.crt`, or `/etc/Client.pem`.
- `/usr/sbin/rc`: extracts `/tmp/cert/cert.sec.zip` via `sectool extract_security_file` with `/usr/etc/cert/FM_pubkey.pem`, concatenates `rootca.pem` + `subca.pem` → `/tmp/cert/CA.pem` (`chmod 755`).
- `/usr/sbin/sercomm_son`: concatenates `DigiCert_Global_G2-root.pem` + `DigiCertGlobalCAG2-int.pem` → `/tmp/cert/CA.pem` (`chmod 755`).
- No scanned binary/script was found creating `/tmp/dls_ca.crt` or `/etc/Client.pem`.
