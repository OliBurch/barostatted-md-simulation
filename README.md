# Barostatted Molecular Dynamics: Methanol Diffusion in Water

Project paper and supporting figures for an investigation into the
components of kinetic energy during a barostatted (NPT-ensemble)
molecular dynamics simulation of methanol diffusing in water.

**Paper title**: *On the Components of Kinetic Energy During a
Barostatted Molecular Dynamics Simulation of Methanol Diffusion in Water*
**Author**: Oliver Burch

## Repo contents

```
main.tex                              LaTeX source for the paper
references.bib                        Bibliography
Project/
  Final commented code.pdf            Annotated print-out of the simulation code
  EUREKA.png                          Key result figure
  Temp comp.png                       Temperature comparison plot
  Raw Temp.pdf                        Temperature time series (raw)
  Raw X.pdf                           Position time series (raw)
  Vel temp.pdf                        Velocity vs. temperature
  Fixed Temp.pdf                      Temperature with fixed conditions
  Fixed X.pdf                         Position with fixed conditions
  Gem Fixed Temp.pdf                  Temperature, gem (?) configuration
  Gem Fixed X.pdf                     Position, gem (?) configuration
  O-H.pdf                             O–H bond / radial distribution related plot
```

## How to build the paper

You need a TeX distribution (TeX Live, MacTeX, or MikTeX). From this
folder:

```
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Or with `latexmk` (recommended — handles the multi-pass dance for you):

```
latexmk -pdf main.tex
```

The output is `main.pdf`.

## Notes

- The MD simulation code itself is included as a PDF (`Project/Final
  commented code.pdf`) — it's an annotated reference rather than a
  re-runnable source file. To rerun the simulation you'd need to
  retype the code from the PDF.
- All result figures were generated from the simulation outputs and
  are stored in `Project/` as PDFs (vector) or PNGs (raster).
