# STARBUG Final Report (IEEE format)

LaTeX source for the ELEC 594 final report *STARBUG: Binary-Compatible VLIW Issue for Embedded RISC-V Through Advisory Bundles*.

## Build

```sh
./build.sh       # or: latexmk -pdf main.tex
```

This produces `main.pdf` and a copy named `STARBUG_Final_Report.pdf` (5 pages including references). The build needs `pdflatex`, `bibtex`, TikZ and pgfplots, all part of a standard TeX Live install. `IEEEtran.cls` (v1.8b) and `IEEEtran.bst` are included in this folder.

## Layout

| file | contents |
|---|---|
| `main.tex` | report text |
| `references.bib` | bibliography (IEEEtran style) |
| `figures/fig-architecture.tex` | Fig. 1, an advisory bundle and the four lanes (TikZ) |
| `figures/fig-pipeline.tex` | Fig. 2, the four-lane pipeline in CORE-V Wally (TikZ) |
| `figures/fig-compiler.tex` | Fig. 3, LLVM passes and the cache-line layout split (TikZ) |
| `figures/fig-speedup.tex` | Fig. 4, speedup over scalar, integer and CMSIS-DSP (pgfplots, data inline) |
| `figures/fig-power.tex` | Fig. 5, estimated core power by component (pgfplots, data inline) |
| `IEEEtran.cls`, `IEEEtran.bst` | IEEE class and bibliography style |

All figures are drawn from source; there are no image files. Every number is from cycle-accurate QuestaSim RTL simulation or from Vivado post-implementation reports for the VCU108 board.
