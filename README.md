# cahier

`cahier` provides a LaTeX package and document class that add a handwriting-paper background to your document.

## Preview

![Rendered output](source.png)

## Download

- [Download cahier.sty](https://raw.githubusercontent.com/aheritianad/cahier/main/cahier.sty)
- [Download cahier.cls](https://raw.githubusercontent.com/aheritianad/cahier/main/cahier.cls)

## Example

### Package

Place `cahier.sty` next to your `.tex` file and save this example as `source.tex`:

```latex
\documentclass[12pt,a4paper]{article}
\usepackage{cahier}
\usepackage[default]{frcursive}
\usepackage{lipsum}

\begin{document}

\lipsum[1]
\begin{equation}
  E = mc^2
\end{equation}
\lipsum[2]

\end{document}
```

### Document class

Place `cahier.cls` and `cahier.sty` next to your `.tex` file, then use `cahier` as the document class. The class loads `cahier.sty` automatically:

```latex
\documentclass{cahier}
\usepackage[default]{frcursive}
\usepackage{lipsum}

\begin{document}

\lipsum[1]
\begin{equation}
  E = mc^2
\end{equation}
\lipsum[2]

\end{document}
```

## Author

[Heritiana Daniel Andriasolofo](https://github.com/aheritianad)
