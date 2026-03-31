
- [返回上一级](install-latex)
- [返回主页](Home)

# 在 VSCode 中配置 LaTeX 环境

> 在 VSCode 上使用 LaTeX 有种“先苦后甜”的感觉：前期配置是较为复杂的，但配置成功后，VSCode 带来的各种效率提升是令人愉悦的。

在完成安装 **LaTeX 发行版**的情况下，在 VSCode 中只需再安装 James Yu 的 LaTeX Workshop 插件，即可构建出 VSCode 上最小规模的、可用的 LaTeX 环境。

不过，完成安装该插件后，需要对**该插件下的文件 `settings.json`** 进行额外的修改。[*Install-LaTeX-Guide-zh-cn*](https://ctan.org/pkg/install-latex-guide-zh-cn) 的第 5 章指路了 [vscode-latex](https://github.com/EthanDeng/vscode-latex) 这一教程。

下面将对该教程的操作进行一定的补充，涉及：
- 说明 `settings.json` 中到底需要改什么。
- 说明怎么安全修改 `settings.json`。
- 提供额外的编译引擎、编译方案，以及建议的插件设置。


## `settings.json` 中到底需要改什么

概括来说就是：
- 补充 `"latex-workshop.latex.tools"` 属性内的内容。
- 修改 `"latex-workshop.latex.recipes"` 属性内的内容。

`"latex-workshop.latex.tools"` 属性内包含的是**编译引擎**的**直接**配置，如`pdflatex`、`xelatex` 等。
> 为什么强调“直接”：这里相当于对编译引擎背后的**可执行文件**进行配置。

`"latex-workshop.latex.recipes"` 属性内则包含的是**编译方案**的**接口**配置，用于定制每次 “`Build LaTeX Project`” 所需要调用的编译引擎。
> 为什么强调“接口”：LaTeX Workshop 插件允许自定义**接口**，其中每个接口**调用单次或多次编译引擎**，如此便构成一个个编译方案。例如，设置接口，使其调用单次、单个引擎；设置接口，使其被运行时依次调用 `pdflatex`、`bibtex`、`pdflatex` 和 `pdflatex`。

目前，`settings.json` 中除上述两个属性对应内容以外的部分均不用修改。


## 怎么安全修改 `settings.json`

首次安装 LaTeX Workshop 插件后，是无法对tex文件进行编译的，因为 `settings.json` 中缺少了 `"latex-workshop.latex.tools"` 属性的配置。
> 会出现例如 `Skipping undefined tool "pdflatex" in recipe "pdflatex."` 的报错。

接下来，按照 vscode-latex 教程的步骤逐步操作，注意：
- 原有的 `"latex-workshop.latex.recipes": [...]` 部分可删掉或**用快捷键 `Ctrl`+`/` 来注释掉**，而其他语句无需改动。
    > 否则会影响到这些语句所映射的编辑器功能。
- 只需将教程示例文件中 `"latex-workshop.latex.tools": [...]`、`"latex-workshop.latex.recipes": [...]` 这两组语句**分别拷贝**过来。在不使用 SumatraPDF 的情况下，其他内容无需拷贝。


## `"latex-workshop.latex.tools"` 内的额外配置

可按需添加。

**`lualatex`**：内嵌 Lua 解释器的编译引擎。
```json
        {
            "name": "lualatex",
            "command": "lualatex",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "%DOC%"
            ]
        },
```

**`biber`**：另一种**参考文献生成**方案，一般搭配 `biblatex` 宏包来使用。
```json
        {
            "name": "biber",
            "command": "biber",
            "args": [
                "%DOCFILE%"
            ]
        },
```

**`makeindex`**：用于生成**索引**，一般搭配 `makeidx` 宏包来使用。
```json
        {
            "name":"makeindex",
            "command":"makeindex",
            "args":[
                "%DOCFILE%"
            ]
        },
```

更多配置详情 [LaTeX Workshop.wiki 中的介绍](https://github.com/James-Yu/LaTeX-Workshop/wiki/Compile#latex-tools)。


## `"latex-workshop.latex.recipes"` 内的额外配置

在添加了上述 `lualatex`、`biber`、`makeindex` 的情况下，`"latex-workshop.latex.recipes"` 内需添加对应的配置：
```json
        {
            "name": "LuaLaTeX",
            "tools": [
                "lualatex"
            ]
        },
        {
            "name": "Biber",
            "tools": [
                "biber"
            ]
        },
        {
            "name":"MakeIndex",
            "tools":[
                "makeindex"
            ]
        },
```


## 建议的插件设置

如下是推荐在 LaTeX Workshop 插件内修改的设置：

- **`Latex > Auto Build > Run`**：设为 `never`。此时，保存文件、改动文件都不会触发自动编译。
- **`Latex > Auto Clean > Run`**：设为 `never`。部分附属文件对 tex 文件分阶段编译、bug 修改至关重要。设为 `never` 后，附属文件的清理归为手动操作。

![](figures/settings-in-vscode.png)
