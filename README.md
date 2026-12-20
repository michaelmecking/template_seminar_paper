This repository provides a LaTeX template for writing a Seminar Paper 
in the Faculty of Electrical Engineering and Information Technology at 
[Technische Hochschule Ingolstadt (THI)](https://thi.de), 
supervised by Prof. Michael Mecking.

Degree (`\studydegree{Bachelor}` or `\studydegree{Master}`) and study programme
(`\programme{...}`) are set in `paper.tex` and appear on the title page.

The language of the paper (English or German) is selected by the babel option
in `paper.tex`: `\usepackage[english]{babel}` or `\usepackage[ngerman]{babel}`.
Title page, headings and the affidavit switch automatically.

If you use LaTeX with a CLI, make sure to run `bibtex paper` (between two
`pdflatex paper` runs) to update your references/bibliography.

The THI logo belongs to [THI](www.thi.de).
