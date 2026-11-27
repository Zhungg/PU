# RISC-V SoC with 8 SRAM Macros: RTL to GDSII on FreePDK45

Physical implementation of `lp_riscv_top`, a low-power RISC-V SoC (RTL derived from the open PULP project), from synthesis to a routed and exported GDSII layout. The design uses eight OpenRAM `sram_32x4096_1rw_wm8` macros and a generated fake pad ring, and was implemented with Cadence Genus and Innovus in the open FreePDK45 / NanGate45 process.

> Author: **Zhungg**

---

## Highlights

Physical numbers come from the Innovus reports in `flow/04_signoff/outputs/reports/`.

| Metric | Result | Evidence |
| --- | --- | --- |
| RTL simulation | Xcelium 23.09: bubble-sort program runs on the RISC-V core, prints "The numbers are sorted!", `$finish` at 22,150 ns | `flow/01_simulation/outputs/logs/xrun_rtl_bubblesort.log` |
| Technology | FreePDK45, NanGate45 standard cells, 10 metal layers | `flow/03_pnr/inputs/libraries/` |
| Macros | 8 x OpenRAM `sram_32x4096_1rw_wm8` | `flow/03_pnr/inputs/innovus.tcl` |
| Instances | 109,725 | `qor_summary.txt` |
| Instance area | 2.585 mm² (1.444 mm² macros, 1.140 mm² standard cells) | `qor_summary.txt` |
| Clock | 20 ns period (50 MHz) | `constraints/lp_riscv_top.sdc` |
| Setup timing | WNS +0.311 ns, TNS 0, 0 violating paths of 7,144 | `signoff_setup_timing/lp_riscv_top_postRoute.summary` |
| Hold timing | WNS 0.000 ns, TNS 0 | `signoff_hold_timing/lp_riscv_top_postRoute_hold.summary` |
| Power | 2.907 mW at default activity 0.2 (0.723 internal, 0.916 switching, 1.267 leakage) | `power.rpt` |
| DRC (`check_drc`) | 0 violations | `drc.rpt` |
| Connectivity (`check_connectivity`) | 0 problems or warnings | `connectivity.rpt` |
| Antenna (`check_antenna`) | 0 violations | `antenna.rpt` |

DRC and connectivity are also at zero after routing and after post-route optimisation (`flow/03_pnr/outputs/reports/route/`, `.../post_route_opt/`).

---

## Repository structure

```
rtl/            RISC-V core, SoC sources, pad ring wrapper and fake pad models
tb/             testbench, memory package and program images (.slm)
constraints/    SDC timing constraints
flow/
  01_simulation/   Xcelium: RTL simulation options, waveform script, log
  02_synthesis/    Genus: synthesis script and reports
  03_pnr/          Innovus: command sequence, settings, design inputs, library definitions,
                   and the reports of every step (init, floorplan, placement, CTS, routing)
  04_signoff/      Innovus sign-off checks: DRC, connectivity, antenna, timing, power
results/        final layout images (to be added)
```

Each `flow/NN_*/` folder holds `inputs/` and `outputs/{logs,reports,screenshots}`.

---

## Flow

1. **Xcelium**: RTL simulation of a bubble-sort program loaded from the `.slm` images (`flow/01_simulation/`).
2. **Genus**: synthesis of the RTL to a gate-level netlist (`flow/02_synthesis/`).
3. **Innovus**: initialisation, floorplan with eight macros and the pad ring, power grid, placement, clock-tree synthesis, routing, post-route optimisation, filler insertion and export of the GDSII, netlists, DEF, SPEF and SDF (`flow/03_pnr/`).
4. **Innovus checks**: DRC, connectivity and antenna verification, plus post-route setup and hold timing and power reporting (`flow/04_signoff/`).

The files under `flow/*/inputs/` are the main tool commands and settings. Flow-control wrappers were removed, so they document the command sequence and are not runnable on their own.

---

## Known limits

- The sign-off checks in this repository are the Innovus built-in checks. No independent layout-versus-schematic comparison is included.
- The antenna result is limited by the library data: the technology LEF carries no antenna rules and the macro LEF carries no antenna areas, so a zero count says that no violation was found with the data available.
- Only RTL simulation is included. No gate-level simulation and no coverage report are part of this repository.
- `rtl/soc/ioring.v` is a rewritten pad ring wrapper. It keeps the port list and the pad instance names of the original, which are fixed by the SoC top level and the placement files, and its cell connections were checked to be identical. The original wrapper is not included because its source carries a confidentiality notice.
- The pad ring is a generated placeholder with no real I/O cells.
- Power is estimated with default activity, not from simulation vectors.

---

## Large files

The GDSII and parasitic files are not included in this version. Layout images will be added under `results/`.

---

## License

No license file is included yet, because parts of the flow are derived from code that carries no explicit license. Choose a license once the origin of each file is confirmed.
