# SynCom98 Atlas

**[打开图谱](https://astudentx.github.io/syncom98-atlas/)** · [菌株目录](https://astudentx.github.io/syncom98-atlas/#directory) · [数据下载](https://github.com/Astudentx/syncom98-atlas/releases/tag/v2026.12.22) · [English](./README.md)

SynCom98 Atlas 收录了从土壤中分离的 **98 株细菌**，涵盖 4 个门、42 个属。每株菌都有独立档案，展示分类信息、基因组图谱、组装质量评估结果和可检索的功能注释。

点击系统树的末端节点即可打开菌株档案，也可以按菌株编号、属名、现用学名或历史名称检索。菌株编号区分大小写，例如 [`ACI1`](https://astudentx.github.io/syncom98-atlas/profiles/ACI1.html) 和 [`Aci1`](https://astudentx.github.io/syncom98-atlas/profiles/Aci1-Paracidovorax.html) 是两株不同的菌。

## 从功能注释查到具体基因

在 *Arthrobacter nicotinovorans* ART1 中，哪些基因带有糖苷水解酶第 13 家族（GH13）注释？

1. 打开 [ART1 的 GH13 检索结果](https://astudentx.github.io/syncom98-atlas/profiles/ART1.html?term=GH13#genes)，可以看到 **11 条预测编码序列（CDS）**。
2. 点击 `ART1001069` 查看坐标和注释。这条 CDS 位于 contig `ART1__1` 正链的 870,929–873,037 bp 区间，同时带有 CBM48 注释。
3. 在基因详情窗口点击 **Record TSV**，可下载单条记录。关闭窗口后点击 **Export results**，可导出全部 11 条检索结果。

## 这 98 株菌是如何选出的

原始菌株库共有 122 株土壤分离菌。按 GTDB R232 分类，其中 118 株可归入 98 个物种，另 4 株只能鉴定到属。**SynCom98-R232** 为每个物种保留一株代表菌。41 个物种依据 `h6` 样品中的检出记录选择代表株，其余 57 个物种依据组装质量选择。各项实验中合成菌群的实际成员以相应的实验设计为准。

## 如何理解注释数量

98 株菌的基因组组装共包含 150 条 contig。在 461,620 条预测 CDS 中，有 **403,773 条（87.5%）** 至少获得一项来自 COG、KEGG Orthology、Gene Ontology、CAZy 或 Pfam 的注释。同一条 CDS 即使在多个数据库中都有注释，统计总数时也只计一次。

- 注释描述的是**预测功能**。确认基因表达或酶活性还需要实验证据。
- 98 株代表菌均使用同一套 **Pfam** 模型库重新注释。共有 383,425 条蛋白获得命中，占全部预测蛋白的 83.06%。图谱为每条命中的蛋白展示最佳匹配。
- **[MIC2](https://astudentx.github.io/syncom98-atlas/profiles/MIC2.html#functions)** 已统一使用 2022 年 4 月 D13 批次的组装和配套记录。2,988 条蛋白的长度均与注释表一致。
- 98 株代表菌的名单和档案链接保持不变。

## 系统发育树

2026 年 12 月 22 日，我们用 MIC2 的 D13 组装和其余 121 株原组装重新构建了无根树。GTDB-Tk 2.8.0 配合 GTDB R232 生成的 bac120 比对经筛选后保留 5,010 个氨基酸比对位置。新旧比对文件和 FastTree 2.2.0 树文件分别逐字节一致，枝长和已报告的支持度均无变化。MIC2 和 MIC3 仍互为姐妹分支。

网站从 122 株树中裁剪出原来的 98 株代表菌。放射状图展示分支关系，外圈柱长表示组装大小。在 **Download data** 中，选择 **Tree topology** 可下载分支关系，选择 **Tree with branch lengths** 可下载带枝长的无根树，枝长单位为每个位点的期望替换数。裁剪时把合并路径上的枝长相加，保留代表菌之间的树上距离。两份 Newick 文件均省略节点支持度。

## 下载数据

点击首页的 **Download data**，可下载菌株目录（TSV）和两种 98 株系统树（Newick）。每株菌的档案还提供基因目录（TSV）、菌株元数据（JSON）和四类 ZIP 文件。可直接查看 [ART1 的下载面板](https://astudentx.github.io/syncom98-atlas/profiles/ART1.html?files=1#overview)。

| 文件名后缀 | 内容 |
| --- | --- |
| `-genome.zip` | 基因组组装序列（FASTA） |
| `-proteins.zip` | 预测蛋白质序列（FASTA） |
| `-features.zip` | 编码序列、tRNA 和 rRNA 的位置及注释（GFF） |
| `-source.zip` | 功能注释表，含新版 Pfam 最佳命中记录 |

[发布版本 v2026.12.22](https://github.com/Astudentx/syncom98-atlas/releases/tag/v2026.12.22) 提供全部 392 个压缩包和 [SHA-256 校验清单](https://github.com/Astudentx/syncom98-atlas/releases/download/v2026.12.22/SHA256SUMS.txt)。

如需离线浏览，将 `index.html` 和 `profiles/` 保存在同一目录下，用启用了 JavaScript 的浏览器打开 `index.html` 即可。如需离线使用下载按钮，请将发布页的 ZIP 文件保存到与网站根文件夹同级的 `release-assets` 文件夹中。

## 引用菌株档案

引用时建议注明菌株编号、参考库版本、发布标签和档案链接。以下以 ART1 为例。

> SynCom98 Atlas. [*Arthrobacter nicotinovorans* ART1](https://astudentx.github.io/syncom98-atlas/profiles/ART1.html). SynCom98-R232, SysCom_261222, v2026.12.22.
