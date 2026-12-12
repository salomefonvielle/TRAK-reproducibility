# Report

Sources of our report on TRAK (course *Fundamentals of reproducible research and free software*, MVA).

- `main.tex`: preamble, title and list of chapters
- `chapters/`: one file per chapter (`\input` in `main.tex`)
- `sample.bib`: bibliography
- `images/`: figures (`scatterplot_trak.png` is the main figure of the TRAK repository, MIT License)

Compile with `pdflatex main && bibtex main && pdflatex main && pdflatex main`.
