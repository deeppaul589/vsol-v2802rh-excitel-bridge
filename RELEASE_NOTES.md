# VSOL V2802RH (`V1.A.3`) — Excitel EPON `0xc7/0x2040` Dynamic Patched Firmware (`v1.0.0`)

Dynamic `0xc7/0x2040` (`vs_auth_key2`) vendor-OAM authentication patch for the **VSOL V2802RH** (`RTL9601D`, 32 MB DDR2, 4 MB SPI NOR) running `V1.A.3`, enabling true Layer-2 SFU bridge mode on Excitel EPON.

## Highlights
- Computes both `OLT` (`0x03 SET`) and `ONU` (`0x01 GET`) MD5 digests **dynamically at runtime** from the active cloned EPON LLID MAC — one firmware image works for any Excitel EPON user.
- **Zero stock bytes overwritten** (only 28 B VSOAM table entry at `0x80619a7c` + 688 B MIPS32 cave at `0x804c4400..0x804c46af` in zero-filled padding).
- Validated via U-Boot RAM boot (`bootm`) and permanent Web UI / SPI flash cold boot in SFU mode (all WAN profiles deleted).

## Asset Checksums
- **File:** `V2802RH_V1.A.3_excitel_0x2040_dynamic.img` (`2,248,848` bytes / `0x225090`)
- **SHA-256:** `81697fee2ca832b6b86dc8fbc8148ae3bd085fe93c81de35f2f60688cb7af1bc`
- **U-Boot `crc32`:** `a4d83d25`
- **OSK 16-bit checksum:** `0x8b53`

> **Warning:** Only for **VSOL V2802RH (`RTL9601D`)** on Excitel **EPON**. Do not flash on other VSOL models or GPON-only units. Keep a stock `V2802RH_V1.A.3.img` + `config.img` backup and a 3.3V USB-to-UART adapter handy.
