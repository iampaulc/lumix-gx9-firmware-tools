# Panasonic Lumix DC-GX9 - Firmware Reverse Engineering & Analysis Toolkit (Read-Only)

Firmware container analysis, partition extraction, and **Ghidra 12.2 ARMv7 C decompilation** (for unencrypted `flg=2` partitions) for the **Panasonic Lumix DC-GX9 (MC282)**, powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)**.

## Highlights

- **Container & Security (`encMode=3 / hashMode=3`)**:
  - Firmware: `GX9__V15.bin` (v1.51 (0x0151)).
  - Partition table: 36 partitions (9 plain `flg=2`, 27 encrypted `flg=3`).
  - **Read-Only Status**: Container header and partition table are readable. Plain `flg=2` partitions are unpacked and decompiled; `flg=3` code partitions are encrypted with a per-model 5-round AES-128-CBC key and signed with **ECDSA P-256** (blocks custom flashing).
- **Extracted Partitions (`decrypted_partitions/`)**:
  - All partitions extracted with `partitions.json` metadata.
- **Ghidra C Decompilation (`ghidra_export/`)**:
  - Headless Ghidra 12.2 ARMv7 C export (`program_all.c` + `functions_index.txt`) for all unencrypted `flg=2` partitions.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `GX9__V15.bin` | Official Panasonic firmware update image |
| `decrypted_partitions/` | Extracted partitions + `partitions.json` |
| `ghidra_export/` | Ghidra 12.2 C decompilation & `functions_index.txt` for plain `flg=2` partitions |

---

## Quick Usage

```bash
# Inspect container & partition table
node open-camera-firmware.mjs info GX9__V15.bin

# Unpack partitions (pass --key <32-hex> if per-model AES key is known)
node open-camera-firmware.mjs unpack GX9__V15.bin decrypted_partitions/
```
