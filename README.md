# Architectural Impact of Die-to-Die Interconnect Faults and Repair on CPU–Cache Chiplet Systems

EE 524 (Advanced Computer Architecture) final project, Fall 2026, by Md Firoz Mahmud. 📄 Report: [`EE524_Final_Report.pdf`](EE524_Final_Report.pdf)

When a processor's L2 cache sits on a separate die, every L1 miss crosses a die-to-die (D2D) link made of thousands of fine-pitch bumps. Bonding defects break some of these bumps, and a spare-lane repair then has two possible outcomes:

- it restores the broken lanes, possibly adding **latency** to every crossing; or
- when the spares run out, it switches off a lane group and leaves a narrower **link**.

This project measures what each outcome costs the processor.

## Method

- **gem5 v25.1** (SE mode, AArch64). An out-of-order Arm core with L1 caches sits on the compute die, and a 256 KB L2 sits on a cache die.
- **Link model.** The L1–L2 crossbar acts as the D2D link and has two knobs: added latency *L* and width *W*. Both were validated cycle-exactly against hand-derived timing (miss latency = 24 + 2L; busy cycles per line = 1 + ⌈64/W⌉).
- **Fault-to-link mapping.** A Monte Carlo model has 16 lane groups of 32 data and 2 spare bumps each (UCIe-A-like, 1:16). It covers both random and clustered (3×3) defects.
- **Workloads.** Twelve programs: microbenchmarks, MiBench and PARSEC 3.0. That is 174 single-core simulations, plus 72 runs with 1, 4 and 8 cores sharing one link.

## Key findings

- **Latency is expensive.** Each added cycle of repair latency costs up to **7.7%** in run time, linear in L.
- **Width is cheap for one core.** Halving the link costs **under 0.7%** for every program.
- **Clustered defects cost almost nothing.** A spare-based rule cannot repair them, so they mostly reduce the width from 64 to 52 or 40 B/cycle. A 64-byte line needs two beats at any width from 32 to 63 B/cycle, so these widths perform the same. Repaired random faults, in contrast, pay the full latency penalty.
- **The costs add.** s(W, L) ≈ s(W) + s(L), to within 0.1 percentage point.
- **Sharing shifts the balance.** With eight cores the link saturates. Halving its width then costs up to 11%, and added latency matters less.

**Design rule:** a repair scheme for this link should add zero cycles. If it can't, disabling the damaged lane group is cheaper for a few cores; for many cores sharing the link, keeping every lane wins.

## Repository layout

```
EE524_Final_Report.pdf   final report
report/                  LaTeX source (main.tex) and figures
```

## Build the report

```bash
cd report
pdflatex main.tex && pdflatex main.tex
```
