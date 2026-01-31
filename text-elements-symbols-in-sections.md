
- [返回上一级](text-elements)
- [返回主页](Home)

# 当特殊字符出现在章节标题、目录、PDF书签

DLMUTHESIS 中导入了 `hyperref` 宏包，用来生成正文中**指定内容**（一般为章节标题）的 PDF 书签，以及各类元素之间的超链接。下面以章节标题为例。当章节标题中包含了**特殊字符、化学式、数学环境下的数学公式（即 `$...$`）** 时，其在对应的 PDF 书签中可能无法正确显现。

此时，可以使用 `hyperref` 宏包提供的 `\texorpdfstring` 命令，来指定同一内容在 `tex` 文件中的形式以及 PDF 书签中的形式。


## 用法

格式为：
```latex
\texorpdfstring{<TEXstring>}{<PDFstring>}
```

一个最小工作示例为：
```latex
\documentclass[BAstem,windows]{dlmuthesis}

\usepackage{mhchem}

\begin{document}

\tableofcontents

\section{\texorpdfstring{$\frac{a}{b}\leq 2$}{a/b<=2}}

\section{\texorpdfstring{\ce{Fe^2+}、\ce{Fe^3+}}{Fe2+、Fe3+}在\texorpdfstring{\ce{Fe3O4}}{Fe3O4}中性质的迁移}

\section{欧拉\texorpdfstring{$\varphi$}{phi}函数的使用}

\end{document}
```

![](figures/texorpdfstring.png)


## 扩展

如果想要将特殊字符、化学式、数学公式**基本无损**的显示在 PDF 书签中，则可以尝试在 `\texorpdfstring` 命令的 `<PDFstring>` 部分使用 **TS1 字符命令**或 **Unicode 字符**。

**TS1 字符命令**可生成 PDF 书签可识别的特殊字符。其特点在于命令拿来即用、效果稳定，然而不足之处在于提供的特殊字符量非常有限。

对应的最小工作示例：
```latex
\documentclass[BAstem,windows]{dlmuthesis}

\usepackage{mhchem}

\begin{document}

\tableofcontents

\section{\texorpdfstring{$a^2+b^2=c^2$}{a\texttwosuperior+b\texttwosuperior=c\texttwosuperior}}

\end{document}
```

![](figures/ts1-symbols.png)


**Unicode 字符** 无法在 LaTeX 内部预先生成，需要借助其他工具，但好处在于字符种类较多、能够基本复刻大部分特殊字符（尤其是数学符号）。

对应的最小工作示例：
```latex
\documentclass[BAstem,windows]{dlmuthesis}

\begin{document}

\tableofcontents

\section{\texorpdfstring{$\sum (\alpha_n+\beta_m)x^n$}{∑(αₙ+βₘ)xⁿ}性质的使用}

\end{document}
```

![](figures/unicode-symbols.png)