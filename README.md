# Lumix DC-GX9 — Firmware Analysis (Read-Only)

- **Firmware**: `GX9__V15.bin (v1.51 / 0x0151, modelId MC282)`
- **Format / Security**: encMode=3 / hashMode=3 (ECDSA P-256 signed)
- **Partitions**: 36 partitions (9 plain `flg=2`, 27 encrypted `flg=3`)
- **Status**: **Read-Only** — Container & partition table inspected with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware). Plain `flg=2` partitions unpacked and exported via Ghidra headless; `flg=3` code partitions require the per-model AES-128 key (and ECDSA P-256 blocks custom flashing).
