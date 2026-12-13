# 01 — Container Format, Partition Layout & Backup Packaging

## 1. `sErCoMm!` Wrapper Header (`.ffw` & `.sec`)

Both firmware updates (`JODU51643_REL_31_00_00_S.ffw`) and configuration backups (`conf_<MAC>.sec`) share the **1,088-byte (`0x440`) `sErCoMm!` container header** implemented by `/usr/sbin/sectool` (`generate_security_file` at `0x13db4`, `extract_file_and_upgrade` at `0x15848`).

| Offset | Size | Field | `.ffw` Firmware Value | `.sec` Backup Value |
| --- | --- | --- | --- | --- |
| `0x000` | 8 B | Magic | `sErCoMm!` | `sErCoMm!` |
| `0x008` | 4 B | Type flag (`uint32_t`) | `1` (firmware) | `0` (backup) |
| `0x00c` | 256 B | Name string | `JODU51643_REL_31_00_00_S_2411041041.zip,buildtime:2411041041` | `log` |
| `0x10c` | 256 B | Version string | `31_00_00` | `0` |
| `0x20c` | 256 B | Subtype/mode | `Full` | `(null)` |
| `0x30c` | 4 B | Plaintext length (`uint32_t` LE) | *(encrypted payload follows)* | `911` (`0x38f`) |
| `0x310` | 32 B | Plaintext SHA-256 digest | — | `9d983b43...e93fc667` |
| `0x330` | 16 B | Random AES-256-CBC IV (`/dev/urandom`) | — | `1c08bb4c...3f12d5b8` |
| `0x340` | 256 B | RSA signature slot (`0x100` B) | Signed (verified for `type == 1`) | Optional (omitted when `argc == 7`) |
| `0x440` | var | AES-256-CBC ciphertext body | — | `944` B (`0x3b0`, `mod 16 == 0`; total `2032` B) |

### Key Derivation (`sectool`)

- Both `generate_security_file` (`0x13db4`) and `extract_file_and_upgrade` (`0x15848`) derive the 32-byte `EVP_aes_256_cbc()` key identically for **type `0`** and **type `1`**:
  - `key = SHA-256(header[0x008 : 0x340])` (`0x338` = 824 bytes, via `FUN_000136f4` / `sha256_digest_message`).
  - `iv = header[0x330 : 0x340]` (16 bytes).
- Type `0` vs. type `1` only gates **RSA signature verification and upgrade execution**, not key derivation.
- Zero references to `/fibonv`, Qualcomm QSEE, TrustZone, or RPMB exist in `sectool`'s decompiled functions.

### Backup Packaging Flow

- **Web UI Backup (`sercomm_cgi` → `/tmp/conf_save_sec.tgz`):**
  ```sh
  /usr/sbin/sectool generate_security_file /tmp/conf/conf_save /tmp/conf.sec 0 log 0
  cd /tmp && tar -zcvf conf_save_sec.tgz conf_%s.sec
  ```
- **Persistent Config Save (`/usr/sbin/backup_security_conf_file.sh`):**
  - Archives `/tmp/conf` into `/data/oem/conf.tar.bz2`, and on `QCOM_FBC` mirrors `/data/oem` to `/fibonvbak` with `fsync -d`.
- **Restore (`sercomm_cfgupload_cgi`):**
  - Calls `/usr/sbin/sectool extract_security_file <in> <out> <pubkey>` to unpack back to `/tmp/conf/conf_save`.

## 2. Firmware Partition Map (`delta/partition_image_map.cfg`)

Non-A/B (`NR`) layout (`partition_a=NA`, `partition_b=NA` for all entries):

| Partition | Image | Size (bytes) |
| --- | --- | --- |
| `sbl` | `xbl.elf` | `682,044` |
| `xbl_config` | `xbl_config.elf` | `101,492` |
| `abl` | `abl.elf` | `274,432` |
| `uefi` | `uefi.elf` | `2,109,440` |
| `boot` | `boot.img` | `16,562,176` |
| `modem` | `NON-HLOS.ubi` | `81,002,496` |
| `system` | `sysfs.ubi` | `68,943,872` |
| `efs2bak` | `efs2bak.bin` | `1,560,576` |

- `XBL_VERSION=BOOT.MXF.1.1.1-00217-Olympic-2_1`, `ABL_VERSION=0003`, `SecBootCertHash` (97 B) bundled.
- Update scripts: `sc_fw_upg.sh` checks `/data` free space (`target_free_size=168` MB) and delegates to `fbc_fw_upg.sh` (checks 4 KB `mark`/`vendor=FIBOCOM`/`product_type=FG170_AP` header/trailer, touches `/data/flag_run_fibo_fota_app`).

## 3. UBI Geometry (`sysfs.ubi`)

- **Min I/O:** `4096 B`
- **LEB Size:** `253,952 B`
- **PEB Size:** `262,144 B` (256 KiB)
- **Block Count:** `263` total (`2` layout, `261` data), Image Seq `2003616402`, Volume `0` (`rootfs`, dynamic, autoresize, PEB range `2–262`).

## 4. Anti-Brick Boundaries

- **Non-A/B Risk:** No fallback slot exists for any partition.
- **Secure Boot:** `SecBootCertHash` indicates signed boot chain validation; unsigned changes to `sbl`/`xbl_config`/`abl`/`uefi`/`boot` risk unbootable hardware.
- **Calibration / NV:** Preserve verified backups of `efs2bak`, `modem`, and `/fibonv` (`8432KiB` UBI) prior to any write operations.
