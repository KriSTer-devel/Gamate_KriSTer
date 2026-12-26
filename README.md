# Bit Corp Gamate for KriSTer (AMD Kria KV260)

KV260 port of **Bit Corp Gamate** (`gamate`) built on the [`KriSTer-devel`](https://github.com/KriSTer-devel) FPGA framework.

## Verification Status

- **Category:** Console
- **Status:** **PORTED + VERILATOR SV-LINT PASS (pending morning Vivado .bit.bin & KV260 HDMI test)**
- **Port Notes:** Fixed p0_sdram.sv forward-ref MODE_*/mode/reset declarations & ADC_BUS inout.
- **Live HDMI Test:** Pending morning KV260 hardware validation with real game ROMs *(no ROMs or BIOS files are included in this repository)*

## Upstream Attribution

- **Upstream MiSTer Core:** [https://github.com/MiSTer-devel/Gamate_MiSTer](https://github.com/MiSTer-devel/Gamate_MiSTer)
- **Upstream Commit:** `8966eaa296e4`

## Repository Layout

- `rtl/` — KV260-ported HDL sources (`pll.sv`, `emu_patched.sv`, `kv260_core_emu_adapter.sv`, and Vivado-patched upstream RTL)
- `kv260/` — Portable Vivado 2024.1 build Tcl (`build_gamate_kv260.tcl`), drop-in core manifest (`gamate.kvcore`), and `manifest.json`

## Building

```bash
git clone https://github.com/KriSTer-devel/Template_KriSTer.git
git clone https://github.com/KriSTer-devel/Gamate_KriSTer.git
git clone https://github.com/MiSTer-devel/Gamate_MiSTer.git Gamate_KriSTer/upstream && git -C Gamate_KriSTer/upstream checkout 8966eaa296e4
export KRISTER_TEMPLATE_DIR="$(pwd)/Template_KriSTer"
export UPSTREAM_CORE_DIR="$(pwd)/Gamate_KriSTer/upstream"
vivado -mode batch -stack 2000 -source Gamate_KriSTer/kv260/build_gamate_kv260.tcl -tclargs --jobs 4
```

## License & Media Policy

This repository contains **source code only**. Zero copyrighted ROMs, BIOSes, bitstreams, or screenshots are distributed here.
