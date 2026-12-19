# VSOL V2802RH (`V1.A.3`) — Excitel EPON `0xc7/0x2040` Patched Firmware & True Bridge (SFU) Guide

Patched **V1.A.3** OSK firmware for the **VSOL V2802RH** (`RTL9601D` EPON ONU) that implements Excitel's proprietary `0xc7/0x2040` (`vs_auth_key2`) vendor-OAM authentication dynamically for **any** cloned EPON MAC, enabling **true Layer-2 SFU bridge mode** with your own router (OpenWrt, pfSense, Linux PC, etc.).

> **⚠️ Warning — Read Before Flashing**
> - **Supported hardware ONLY:** VSOL **V2802RH** (`RTL9601D`, 32 MB DDR2, 4 MB SPI NOR flash) running `V1.A.3`. Do **not** flash on other VSOL models, different chipsets, or GPON-only units.
> - **Flash at your own risk.** Keep a 3.3V USB-to-UART adapter handy for U-Boot recovery (`9601D#`) and keep a backup of stock `V2802RH_V1.A.3.img` + your config backup (`config.img`).

---

## Repository Contents

- [`firmware/V2802RH_V1.A.3_excitel_0x2040_dynamic.img`](firmware/V2802RH_V1.A.3_excitel_0x2040_dynamic.img) — Patched `V1.A.3` OSK firmware image (`2,248,848` bytes)
- [`firmware/SHA256SUMS.txt`](firmware/SHA256SUMS.txt) — SHA-256 verification file
- [`slides/excitel-onu-auth-slides.pdf`](slides/excitel-onu-auth-slides.pdf) *(also [`.pptx`](slides/excitel-onu-auth-slides.pptx))* — 6-slide visual walkthrough of Excitel's 4-layer ONU check, the UART `0x87` failure message, and the two-way `0xc7/0x2040` MD5 handshake

---

## Why Stock VSOL Firmware Fails on Excitel EPON

### Excitel's 4-Layer ONU Validation Stack
Excitel validates EPON ONUs across four independent layers. Cloning your ISP ONT's MAC gets you past Layers 1 and 2 — which is why the **PON LED turns solid green** and the Web UI says **Registered** — before Layer 3 silently blocks all traffic:

| Layer | Protocol / Check | Stock `V1.A.3` | Notes |
| --- | --- | --- | --- |
| **1. Fiber Link** | EPON MPCP (`PON MAC ...:00`) | **PASS** | OLT assigns LLID `0`; PON LED turns solid green (different from GPON SN/PLOAM) |
| **2. Standard OAM** | IEEE 802.3ah OAM + CTC Discovery + LOID | **PASS** | Web UI reports `Registered` with healthy optical power |
| **3. Hidden Vendor Gate** | Vendor OAM `0xc7/0x2040` (`vs_auth_key2`) | **FAIL (`0x87`)** | Bidirectional MD5 challenge-response; failure silently blackholes data forwarding |
| **4. BRAS PPPoE** | Untagged PPPoE + CHAP (`WAN MAC ...:02`) | **MAC-LOCKED** | `PADI` answered for any MAC, but CHAP login is locked to the original ONT's WAN MAC |

### UART Capture & Exact `0x87` Failure Message
This failure is **never shown in the Web UI or Telnet** — it is only visible on the physical 3.3V UART console after enabling full OAM debug logging with `oamcli set dbgflag 0xffffffff`:

```text
# 1. OLT -> ONU: Organization-Specific OAM Variable Set (0xc7 / 0x2040)
fe 80 14 a8 03 c7 20 40 40
<32-byte lowercase ASCII hex MD5> <32-byte NUL padding>

# 2. Stock VSOL -> OLT: Failure Response (VarNoResource)
fe 80 14 a8 04 c7 20 40 87

# 3. Patched VSOL -> OLT: Expected Success Response (SETOK)
fe 80 14 a8 04 c7 20 40 80
```

| Bytes | Meaning |
| --- | --- |
| `fe` | IEEE 802.3ah Organization-Specific OAMPDU (`0xfe`) |
| `80 14 a8` | VSOL **OUI** (*Organizationally Unique Identifier* — 3-byte vendor ID) |
| `03` / `04` | Extended Variable Set Request (`0x03`) / Response (`0x04`) |
| `c7` / `20 40` | Branch `0xc7`, Leaf `0x2040` (`vs_auth_key2`) |
| `40` | Variable width = `0x40` (64 bytes: 32-byte ASCII hex MD5 + 32 NUL bytes) |
| `87` / `80` | `0x87` = `VarNoResource` (stock missing handler) vs `0x80` = `SETOK` (patched) |

### The 30-OUI Fallback Waterfall & Silent Data-Plane Blackhole
After stock `V1.A.3` returns `0x87` under VSOL's OUI (`80:14:a8`), the OLT **does not drop the fiber link**. Instead, it retries the exact same `0xc7/0x2040` challenge across **30 fallback Excitel-approved vendor OUIs** — starting with **`b4:f9:49` (Optilink)**, followed by DBC / GoIP / XPS and 27 others — receiving `0x87` on all 30. It then skips China Telecom (CTC) provisioning (`MAC Aging 300`, `PortLoopDetect`, optics telemetry polling) and silently drops all user-plane forwarding (`diag` → `mib dump counter port 2` shows `ifOutBroadcastPkts` incrementing on PPPoE `PADI`s while `ifInUcastPkts` remains flat at `1`, producing `Timeout waiting for PADO packets`).

Seeing Optilink (`b4:f9:49`) as fallback OUI #1 led to reverse-engineering Optilink's public Linux firmware (`eponoamd`, `libmib.so`, and its XOR-obfuscated `.tmplockfile`), which revealed the exact bidirectional `vs_auth_key2` handshake:

1. **OLT → ONU `var set 0xc7/0x2040` (`opcode 0x03`):** sends `MD5("<MAC_UPPER><secret>Olt")` (32-byte lowercase ASCII hex, NUL-padded to 64 bytes).
   - This patched build reads the live LLID MAC at runtime, verifies all 32 digest bytes, and replies **`0x80` (`SETOK`)** (or `0x86` `VarBadParameters` on mismatch).
2. **OLT → ONU `var get 0xc7/0x2040` (`opcode 0x01`, sent ~55 ms later):** queries `0xc7/0x2040`.
   - This patched build dynamically allocates 64 bytes, computes `MD5("<MAC_UPPER><secret>Onu")` (32-byte lowercase ASCII hex + 32 NUL bytes), and returns it — immediately unlocking CTC provisioning and full Layer-2 forwarding with zero fallback retries.

---

## Release Artifact & Checksums

| Field | Value |
| --- | --- |
| Filename | `V2802RH_V1.A.3_excitel_0x2040_dynamic.img` |
| Baseline | Stock `V2802RH_V1.A.3.img` (`Sat Jun 29 10:32:55 2024`, SHA-256 `e98292ed459445ed9131cfb2db40b1cf7a59d40158dfe7783ea459974b066575`) |
| File Size | `2,248,848` bytes (`0x225090`) |
| SHA-256 | `81697fee2ca832b6b86dc8fbc8148ae3bd085fe93c81de35f2f60688cb7af1bc` |
| U-Boot `crc32` | `a4d83d25` |
| OSK Header Checksum | `0x8b53` (valid 16-bit one's-complement over `0x40..EOF`) |
| SPI Flash Range | `0x27000..0x24c090` (leaves U-Boot `0x0..0x24fff`, `hw config` `0x25000..0x26fff`, and `sw config` `0x3f0000..0x3fffff` untouched) |

Verify the download before flashing:
```bash
cd firmware && sha256sum -c SHA256SUMS.txt
# Expected: V2802RH_V1.A.3_excitel_0x2040_dynamic.img: OK
# SHA-256:  81697fee2ca832b6b86dc8fbc8148ae3bd085fe93c81de35f2f60688cb7af1bc
```

---

## Summary of Binary Modifications

Diffing the decompressed `V1.A.3` kernel binary (`12,546,840` bytes loaded at `0x80000000`) confirms **zero existing stock code or data bytes were overwritten** — only two previously all-`0x00`, unreferenced regions were populated:

1. **VSOAM `0xc7` Dispatch Table (`0x80619a7c..0x80619a97`, 28 bytes):**
   - Registers branch `0xc7` / leaf `0x2040` (`"vs_auth_key2"`), pointing `GET` → `0x804c4540` and `SET` → `0x804c4600`, preserving the all-zero terminator/sentinel at `0x80619ad0`.
2. **Dynamic MIPS32 Code & Data Cave (`0x804c4400..0x804c46af`, 688 bytes in `.text` padding):**
   - **Helper (`0x804c4440..0x804c452f`):** calls stock MIPS16e LLID lookup (`0x8027f89d`) to fetch the active EPON LLID MAC at runtime, formats it to 12 uppercase hex chars, appends the Excitel XPS key + `"Olt"`/`"Onu"`, and calls stock MD5 (`0x8011de5c`).
   - **`GET` Handler (`0x804c4540..0x804c45db`):** allocates 64 bytes via stock `malloc` (`0x80007d94`), zero-fills it, computes the `"Onu"` digest, and sets `varWidth = 0x40`.
   - **`SET` Handler (`0x804c4600..0x804c46af`):** computes the `"Olt"` digest, compares 32 bytes against the OLT payload, and replies `0x80` (`SETOK`) on match or `0x86` (`VarBadParameters`) on mismatch.

---

## Step-by-Step Setup Guide

### 1. Gather Info from Your Existing ISP ONT (Genexis, etc.)
Before disconnecting your ISP ONT, note down:
- **EPON / PON MAC** (example: `AA:BB:CC:DD:EE:00`) — used by the VSOL to register on the OLT.
- **PPPoE WAN MAC** (often PON MAC + 2, example: `AA:BB:CC:DD:EE:02`) — Excitel ties PPPoE CHAP authentication to this MAC.
- **PPPoE Username & Password** (untagged, VLAN disabled).

### 2. Clone the EPON MAC onto the VSOL
Connect to the VSOL Web UI (`http://192.168.10.1/`, set your PC's Ethernet to static `192.168.10.12/24` if needed):
1. Go to **Admin → Backup/Restore** and save a backup (`config.img`) of your current configuration.
2. Edit a copy of `config.img` (plain XML) to set `EPON_LLID_TBL`'s `MacAddr` to your ISP ONT's **EPON MAC** (12 lowercase hex digits, no colons), e.g.:
   ```bash
   sed 's/<V N="MacAddr" V="[0-9a-f]*"\/>/<V N="MacAddr" V="aabbccddee00"\/>/' config.img > config-cloned.img
   ```
3. Restore `config-cloned.img` in **Admin → Backup/Restore** (the VSOL will reboot).
4. *(Optional, via UART/Telnet)* If your OLT checks `ELAN_MAC_ADDR` / vendor ID, match `PON_VENDOR_ID` and `ELAN_MAC_ADDR` via `flash set` as needed.

### 3. Flash the Patched Firmware

#### Method A — Web UI Upgrade (Simplest)
1. Open **`http://192.168.10.1/` → Admin → Firmware Upgrade**.
2. Upload **`V2802RH_V1.A.3_excitel_0x2040_dynamic.img`** and click **Upgrade**.
3. Wait ~60–90 seconds for flash erase/write and automatic reboot (do **not** unplug power while flashing).

#### Method B — U-Boot via UART + TFTP (Safest — Lets You RAM-Test First)
Connect 3.3V UART (`TX`, `RX`, `GND` — **do not connect VCC**, `115200 8N1`), start a TFTP server on `192.168.10.12:69` serving `V2802RH_V1.A.3_excitel_0x2040_dynamic.img`, reboot the VSOL, and press a key to stop at `9601D#`:

```text
setenv ipaddr 192.168.10.1
setenv serverip 192.168.10.12
tftp 81000000 V2802RH_V1.A.3_excitel_0x2040_dynamic.img
crc32 81000000 225090
```
**Verify `crc32` prints `a4d83d25`** before doing anything else.

- **Optional non-destructive RAM test (zero SPI risk):**
  ```text
  bootm 81000000
  ```
- **Permanent SPI flash write (from `9601D#` after `crc32` matches `a4d83d25`):**
  ```text
  sf erase 27000 +225090
  sf write 81000000 27000 225090
  cp.b 9fc27000 82000000 225090
  cmp.b 81000000 82000000 225090
  ```
  Confirm `cmp.b` prints **`Total of 2248848 bytes were the same`** (if not, re-run `sf erase` + `sf write` without resetting), then reboot:
  ```text
  reset
  ```

### 4. Enable True Layer-2 Bridge Mode (SFU Mode)
> **Important:** Do **not** create an HGU "Bridged WAN" entry in the Web UI — on `V1.A.3`, HGU mode leaves LAN Port 0/1 on `VID 9` (members `0,1,3`) while the Bridge WAN sits on `VID 3446` (members `2,3`), isolating LAN broadcasts (`PADI`) from PON Port 2.

Instead, use **SFU mode**:
1. Open **`http://192.168.10.1/` → Network → WAN**.
2. **Delete every WAN connection** and apply.
3. Because this firmware runs in Hybrid Mode, deleting all WAN profiles automatically switches the VSOL into **SFU mode** (`oamcli set devmode bridge`, disabling HGU VLAN isolation and DHCP server).
4. **Bonus:** The Web UI at `192.168.10.1` remains reachable on the second LAN port (static `192.168.10.x/24` on your PC/router) even in SFU mode!

### 5. Configure PPPoE on Your Router (OpenWrt / Linux / pfSense)
Connect your router's WAN port to the VSOL's **blue (2.5G / Port 0)** Ethernet port and configure:
- **Protocol:** PPPoE
- **VLAN:** Untagged (no VLAN ID)
- **Cloned WAN MAC:** Your ISP ONT's PPPoE WAN MAC (e.g. `AA:BB:CC:DD:EE:02`)
- **Username / Password:** Your Excitel PPPoE credentials
- **MTU / MRU:** `1484` (or `1492`; `1484` with MSS clamping `1444` is recommended if you see TLS stalls)

Plug in the SC/APC fiber cable, wait ~45 seconds after boot for EPON registration and LAN ports to come up, and your router will connect via PPPoE automatically.

---

## Verification & Troubleshooting (UART `AP#` / `RTK.0>`)

| Check | Command | Expected Output |
| --- | --- | --- |
| Registered EPON MAC | `diag` → `epon get llid-table` | Shows your cloned EPON MAC on LLID `0`, `valid` |
| OAM `0xc7/0x2040` handshake | `oamcli set dbgflag 0xffffffff` *(before plugging fiber; `0x0` to turn off)* | `c7 20 40 80` (`SETOK`) on `var set`, followed by 64-byte MD5 reply on `var get` |
| Fiber TX/RX counters | `diag` → `mib dump counter port 2` | `ifOutBroadcastPkts` rises on `PADI`; `ifInUcastPkts` rises on `PADO`/session traffic |

---

## Rollback to Stock Firmware

To restore stock `V2802RH_V1.A.3.img` (`2,248,668` B = `0x224fdc`, CRC32 `0574a576`):
- **Web UI:** Upload `V2802RH_V1.A.3.img` under **Admin → Firmware Upgrade**.
- **U-Boot (`9601D#`):**
  ```text
  tftp 81000000 V2802RH_V1.A.3.img
  crc32 81000000 224fdc
  sf erase 27000 +224fdc
  sf write 81000000 27000 224fdc
  cp.b 9fc27000 82000000 224fdc
  cmp.b 81000000 82000000 224fdc
  reset
  ```
