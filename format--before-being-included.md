
- [返回上一级](format)
- [返回主页](Home)

# 被 CNKI/VIP 收录前的处理

当硕士、博士学位论文被定稿、提交后，校方会对论文进行处理，然后上传到各大数据库，直至被 CNKI、VIP 等收录。从**结果**来看，与原稿相比，收录后的学位论文会隐去包括但不限于如下涉及**个人信息**的部分：
- 原创性声明
- 授权使用声明
- 致谢
- 作者简历
- 作者攻读学位期间的科研成果

而在 DLMUTHESIS 中，上述内容都对应着**独立的页面或命令**，因此可以被安全隐去（或删除）。于是，本文将介绍：如何在不影响到其他内容的情况下隐去上述内容。

> 注：学生一般不会涉及到本文的操作。本文的出发点则是为了进一步表现 DLMUTHESIS 的适用性、重塑性。

如下介绍针对不同的**学位类别**给出了对应的操作步骤。总的来说，所有操作只在**主文档**内进行，本质上是针对对应内容的代码的**注释**。


---

## `MA` 类别

进入主文档(以 `./main_MA.tex` 为例)。然后，依次注释如下片段：

- 原创性声明：

```latex
\OriginalityStatement
```

- 致谢：

```latex
\input{mainbody/MA/acknowledgement}
\clearpage
```

- 作者简历及攻读硕士学位期间的科研成果：

```latex
\input{mainbody/MA/personalcvs}
\presetupOFpersonalcv
\nextpages{personalcv}
```

- 授权使用声明：

```latex
\AuthorizationStatement
```


---

## `DOC` 类别

进入主文档(以 `./main_DOC.tex` 为例)。然后，依次注释如下片段：

- 原创性声明 + 授权使用声明:

```latex
\OriginalityANDAuthorization
```

- 作者简历及攻读硕士学位期间的科研成果：

```latex
\input{mainbody/DOC/personalcvs}
\presetupOFpersonalcv
\nextpages{personalcv}
```

- 致谢：

```latex
\input{mainbody/DOC/acknowledgement}
```


---

## `MAlaw` 类别

进入主文档。然后，依次注释如下片段：

- 原创性声明：

```latex
\OriginalityStatement
```

- 攻读学位期间公开发表论文：

```latex
\input{mainbody/<章节文件夹名称>/authorachievements}
\clearpage
```

- 致谢：

```latex
\input{mainbody/<章节文件夹名称>/acknowledgement}
\clearpage
```

- 作者简介：

```latex
\input{mainbody/<章节文件夹名称>/authorintroduction}
\presetupOFpersonalcv
\nextpages{personalcv}
```

- 授权使用声明：

```latex
\AuthorizationStatement
```


---

## `MAmarxism` 类别

- 原创性声明 + 授权使用声明：

```latex
\OriginalityANDAuthorization
```

- 攻读学位期间公开发表论文：

```latex
\input{mainbody/<章节文件夹名称>/authorachievements}
\clearpage
```

- 致谢：

```latex
\input{mainbody/<章节文件夹名称>/acknowledgement}
\clearpage
```

- 作者简介：

```latex
\input{mainbody/<章节文件夹名称>/authorintroduction}
\presetupOFpersonalcv
\nextpages{personalcv}
```


---

## `DOClaw` 类别

- 原创性声明 + 授权使用声明：

```latex
\OriginalityANDAuthorization
```

- 攻读学位期间公开发表论文：

```latex
\input{mainbody/<章节文件夹名称>/authorachievements}
\clearpage
```

- 致谢：

```latex
\input{mainbody/<章节文件夹名称>/acknowledgement}
\clearpage
```

- 作者简介：

```latex
\input{mainbody/<章节文件夹名称>/authorintroduction}
\presetupOFpersonalcv
\nextpages{personalcv}
```


---

## `DOCmarxism` 类别

- 原创性声明 + 授权使用声明：

```latex
\OriginalityANDAuthorization
```

- 攻读学位期间公开发表论文：

```latex
\input{mainbody/<章节文件夹名称>/authorachievements}
\clearpage
```

- 致谢：

```laetx
\input{mainbody/<章节文件夹名称>/acknowledgement}
\clearpage
```

- 作者简介：

```latex
\input{mainbody/<章节文件夹名称>/authorintroduction}
\presetupOFpersonalcv
\nextpages{personalcv}
```
