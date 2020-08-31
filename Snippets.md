## Snippets in the preamble

### Preamble snippet for Sublime Text 3

Create a Snippet from _Tools > Snippets..._, paste the following block and save as `note.sublime-snippet`:

```xml
<snippet>
	<content><![CDATA[
%!TEX TS-program = xelatex
%!TEX encoding = UTF-8 Unicode
\documentclass[11pt,a4paper]{article}
\usepackage{ckunte}
\title{${1:Title}}
\author{C Kunte}

\begin{document}

  \maketitle

\end{document}
]]></content>
	<tabTrigger>note</tabTrigger>
	<scope>text.tex.latex</scope>
</snippet>
```

Then type `note` and hit tab for the above to appear in-place. The custom style [`ckunte.sty`][ck] (saved as `~/texmf/ckunte.sty` and covered by the call `\usepackage{ckunte}`) covers most of the below individual preamble elements, and are provided for clarity.

[ck]: https://github.com/ckunte/templates/blob/master/texmf/ckunte.sty "templates/ckunte.sty at master · ckunte/templates · GitHub"

### All captions in italics (preamble)

```latex
\usepackage[font=it]{caption}
```

### Custom font (preamble)

```latex
\usepackage[proportional,osf,scaled=1.064]{erewhon}
\usepackage[erewhon,vvarbb,bigdelims]{newtxmath}
%\usepackage[bitstream-charter]{mathdesign}
%\usepackage{ebgaramond}
%\usepackage{fourier} % Utopia fourier fonts with math support (erewhon is similar)
```

Many fonts with Math support are available at [LaTeX Font Catalogue](https://tug.org/FontCatalogue/mathfonts.html).

### Degree symbol (preamble)

```latex
\def\deg{\ifmmode^\circ\else$^\circ$\fi} % degree symbol
```

### Document class for article (preamble)

```latex
%!TEX TS-program = xelatex
%!TEX encoding = UTF-8 Unicode
\usepackage[a4paper,12pt]{article} % article
```

### Document class for letter (preamble)

```latex
%!TEX TS-program = xelatex
%!TEX encoding = UTF-8 Unicode
\usepackage[a4paper,12pt]{letter} % letter  
```

### Geometry (preamble)

```latex
\usepackage[margin=1.25in]{geometry} % simplest option
\usepackage[total={5.3in,8.7in}]{geometry} % custom margins
```

### Para spacing (preamble)

```latex
\setlength\parskip{3pt}
```

### Sentence case titles (preamble)

```latex
\renewcommand*\listtablename{List of tables}
\renewcommand*\listfigurename{List of figures}
```

### Small caps sections (preamble)

```latex
\usepackage{sectsty}
\sectionfont{\rmfamily\mdseries\normalsize\Large\scshape\MakeLowercase}
\subsectionfont{\rmfamily\mdseries\normalsize} 
\subsubsectionfont{\rmfamily\mdseries\itshape\normalsize}
```

### Style list descriptions (preamble)

```latex
\usepackage{enumitem}
\setlist[description]{font=\normalfont\emph}
```

For a multiline description (nearly like a table)

```latex
\usepackage{enumitem}
\setlist[description]{style=multiline,leftmargin=3cm,font=\normalfont\emph}
```

## Snippets in the main content

### Title

Prepopulate `title{}`, `\author{}` in the preamble (date is auto-generated; which can be overriden by explicitly calling `\date{}` and prepopulating it with a date like `\date{January 1, 1990}`. `\maketitle` in the body pulls pre-populated title author (and date, if provided) information and prints it as a heading.

```latex
\title{Title here}
\author{Author 1 \\ Some dept \and Author 2 \\ Some other dept}
\date{\today}
\usepackage[pdfusetitle]{hyperref} % uses above info
\maketitle
```

### Date

```latex
\the\year % produces just the year
{\the\month}/{\the\year} % produces in the format 9/2016
\date{\today} % produces today's full date
```

### Figure

```latex
\begin{figure}[H]
\centering
\includegraphics[angle=0,width=1.0\textwidth]{fname}
\caption{Description}
\label{fig:fname} 
\end{figure}
```
Requires `\usepackage{float}` in the preamble.

Or use a snippet `fig.sublime-snippet` under _Data > Packages > User_ in Sublime Text:

```xml
<snippet>
    <content><![CDATA[
\begin{figure}[H]
  \centering
  \includegraphics[angle=0,width=1.0\textwidth]{${1:filename}}
  \caption{${2:Description}}
  \label{fig:${1:filename}} 
\end{figure}
]]></content>
    <tabTrigger>fig</tabTrigger>
    <scope>text.tex.latex</scope>
</snippet>
```

### Generating graphs as a figure

```latex
\begin{figure}[H]
  \centering
  \begin{tikzpicture}
    \begin{axis}[
      xlabel=$x$,
      ylabel={$f(x) = x^2 - x + 4$}]
      \addplot +[mark=none]{x^2 - x + 4};
      \addplot +[mark=none]{x^2 + x + 2};
      \addlegendentry{Curve 1}
      \addlegendentry{Curve 2}
    \end{axis}
  \end{tikzpicture}
  \caption{Graphing example} 
  \label{fig:fname}
\end{figure}
```
Requires `\usepackage{float,pgfplots}` in the preamble.

### Graphs generated using matplotlib

The python plot script requires the following to generate a .pgf plot file:

```python
import numpy as np
import matplotlib
matplotlib.use("pgf")
matplotlib.rcParams.update({
    "pgf.texsystem": "xelatex", # Needs this engine pre-installed
    'font.family': 'Erewhon',   # This is an example. Use the font used for the document
    'text.usetex': True,
    'pgf.rcfonts': False,
})
import matplotlib.pyplot as plt
```

And these lines for scaling the plot:

```python
fig = plt.gcf()
fig.set_size_inches(5.0, 3.75)
plt.savefig('someplot.pgf')
```

Often the plot generated has font sizes a tad too large. Fix this by (a) performing a REGEX search to find all `\fontsize` occurrences within `someplot.pgf` file (used here as an example), (b) select all occurrences, and delete these occurrences. The following can be used for REGEX search in Sublime Text:

```perl
\\fontsize{[0-9]{1,}.[0-9]{1,}}{[0-9]{1,}.[0-9]{1,}}
```

This will remove the hard-coded font-size in `someplot.pgf` file, and force the plot to use document font size.

### Table

```latex
\begin{table}[H]
\caption{Description}
\label{tab:tname}
\centering
\begin{tabular}{l c}
  Model & $\sigma$ (Std.dev.) \\
  Full spectrum & 0.358 \\
Narrow band & 0.343 \\
Full spectrum / narrow band & 1.040 \\
\end{tabular}
\end{table}
```
Requires `\usepackage{float}` in the preamble.

Or use a snippet `tabl.sublime-snippet` under _Data > Packages > User_:

```xml
<snippet>
    <content><![CDATA[
\begin{table}[H]
\caption{${1:Description}}
\label{tab:${2:tname}}
\centering
  \begin{tabular}{+l^c}
         Label1 & Label2 \\\\
  \rowstyle{\itshape}
  Full spectrum & 0.358 \\\\
    Narrow band & 0.343 \\\\
  \end{tabular}
\end{table}
]]></content>
    <tabTrigger>tabl</tabTrigger>
    <scope>text.tex.latex</scope>
</snippet>
```

### Long table

```latex
\begin{longtable}{r p{0.65\linewidth}}
\caption{Facility features} \\ % if added, then table gets a number 
Platform ID & Crux \\
Location & Offshore Northwest Australia \\
 Water depth & 165m \\
\label{tab:tname} % if added, then table gets a number
\end{longtable}
```
Requires `\usepackage{longtable}` in the preamble.

### Default row height can be set as follows in the preamble

```latex
\setlength{\extrarowheight}{2.5pt}  
```

### Index elements

```latex
\tableofcontents
\listoftables
\listoffigures
```

### Referencing

Add the following in preamble for section symbol to appear preceding the referenced number. Ensure these lines are after `\hyperref` call in the preamble.

```latex
\def\sectionautorefname{\S}
\def\subsectionautorefname{\S}
\def\subsubsectionautorefname{\S}
```

Then in the content, use these:

```latex
\autoref{fig:fname} 
\autoref{sec:sname} % section
\autoref{sub:suname} % subsection
\autoref{ssub:ssuname} % subsubsection
\autoref{tab:tname} % table
\cite{bname} % referencing from bibliography
```

`\autoref{tab:tname}` enables linking `Table 1`, which is an easier target to click and navigate to. Other option is to manually specify link type like so `Figure~\ref{fig:fname}`.

### Appendix (produces alphabetically ordered appendices)

```latex
\appendix
\addcontentsline{toc}{section}{Appendices}
\section*{Appendices}

\section{Some appendix} % (fold)
\label{sec:someappendix}
% section someappendix (end)

\section{Some other appendix} % (fold)
\label{sec:someotherappendix}

% section someotherappendix (end)
```

Sections like `Summary` that are not numbered are coded as follows in order to be linked in the TOC.

### Phantom sections

```latex
\phantomsection\addcontentsline{toc}{section}{Summary}
\section*{Summary} % (fold)
\label{sec:summary}

\input{sum.tex}
% section summary (end)
```

### Include pdf file(s)

```latex
\includepdf[scale=1.0,angle=0,pages={-},pagecommand=\section{}]{incl/fname.pdf}
```
Requires `\usepackage{pdfpages}` in the preamble.

### Certain pages in landscape.

```latex
\begin{landscape}
\input{asectionhere}
\end{landscape} 
```
Requires `\usepackage{pdflscape}` in the preamble.

### Text color

```latex
\textcolor{red}{text to color here}
```

### Bibliography

```latex
\phantomsection\addcontentsline{toc}{section}{References}
\begin{thebibliography}{9}

\bibitem{2fb}
API, 
\emph{Recommended Practice for the Design of Offshore Facilities Against 
Fire and Blast Loading},
API RP 2FB,
First edition, April 2006,
Reaffirmed, January 2012.

\bibitem{u1}
Tore H. Soreide, Jorgen Amdahl, Ernst Eberg, Tore Holmas and Oyvind Hellan,
\emph{USFOS: A Computer program for progressive collapse analysis of steel 
offshore structures. Theory manual}, 
April 1993.

\end{thebibliography}
```
