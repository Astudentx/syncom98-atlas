# SynCom98 Atlas

**[Open the atlas](https://astudentx.github.io/syncom98-atlas/)** · [Strain directory](https://astudentx.github.io/syncom98-atlas/#directory) · [Data release](https://github.com/Astudentx/syncom98-atlas/releases/tag/v2026.12.18) · [简体中文](./README.zh-CN.md)

SynCom98 Atlas is an interactive reference for **98 soil bacterial isolates** spanning 42 genera and 4 phyla. Each strain has a dedicated profile with its taxonomic classification, genome map, assembly quality estimates and searchable functional annotations.

Select a tip on the tree or search by strain ID, genus, current species name or historical name. Strain IDs are case-sensitive. For example, [`ACI1`](https://astudentx.github.io/syncom98-atlas/profiles/ACI1.html) and [`Aci1`](https://astudentx.github.io/syncom98-atlas/profiles/Aci1-Paracidovorax.html) are different isolates.

## From a functional annotation to a gene

Which genes in *Arthrobacter nicotinovorans* ART1 carry a glycoside hydrolase family 13 (GH13) annotation?

1. Open [GH13 in ART1](https://astudentx.github.io/syncom98-atlas/profiles/ART1.html?term=GH13#genes). The gene browser lists **11 predicted coding sequences (CDS)**.
2. Select `ART1001069` to see its coordinates and annotations. This CDS spans positions 870,929–873,037 on the forward strand of contig `ART1__1` and also carries a CBM48 annotation.
3. In the gene details window, choose **Record TSV** to save one record. Close the window and choose **Export results** to save all 11 matches.

## What the collection represents

Of the 122 isolates in the original collection, 118 fell into 98 species under GTDB R232. The remaining four could be classified only to genus. **SynCom98-R232** includes one representative per species. The project selected representatives based on detection in sample `h6` for 41 species and on assembly quality for the other 57. The composition of each experimental community depends on the study design.

## Reading the annotation counts

Across 150 contigs, **395,530 of 461,620 predicted CDS (85.7%)** have at least one annotation from COG, KEGG Orthology, Gene Ontology, CAZy or Pfam. The total counts each CDS once, even when several sources annotate it.

- Annotations describe **predicted functions**. Establishing gene expression or enzyme activity requires experimental evidence.
- **Pfam** records are available for 48 isolates. The other 50 files contain only a header, so the atlas reports `NA` for those isolates.
- For **[MIC2](https://astudentx.github.io/syncom98-atlas/profiles/MIC2.html#functions)**, protein lengths differ between the FASTA file and the annotation table for 35 CDS. Select **Review 35 records** to inspect them.

## Download data

On the homepage, select **Download data** for the strain catalog (TSV) and the collection tree (Newick, without branch lengths). Each strain profile offers a gene catalog (TSV), strain metadata (JSON) and four ZIP archives. [Open the ART1 download panel](https://astudentx.github.io/syncom98-atlas/profiles/ART1.html?files=1#overview).

| Archive suffix | Contents |
| --- | --- |
| `-genome.zip` | Genome assembly in FASTA format |
| `-proteins.zip` | Predicted protein sequences in FASTA format |
| `-features.zip` | Coding sequence, tRNA and rRNA features in GFF format |
| `-source.zip` | Original functional annotation tables |

[Release v2026.12.18](https://github.com/Astudentx/syncom98-atlas/releases/tag/v2026.12.18) contains all 392 archives and a [SHA-256 checksum list](https://github.com/Astudentx/syncom98-atlas/releases/download/v2026.12.18/SHA256SUMS.txt).

To browse offline, keep `index.html` and `profiles/` together and open `index.html` in a browser with JavaScript enabled. Download the ZIP files separately from the release.

## Referencing a strain

Include the strain ID, collection version, release tag and profile link, as in this example.

> SynCom98 Atlas. [*Arthrobacter nicotinovorans* ART1](https://astudentx.github.io/syncom98-atlas/profiles/ART1.html). SynCom98-R232, v2026.12.18.
