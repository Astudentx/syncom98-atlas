# SynCom98 Atlas

**[Open the atlas](https://astudentx.github.io/syncom98-atlas/)** · [Strain directory](https://astudentx.github.io/syncom98-atlas/#directory) · [Data release](https://github.com/Astudentx/syncom98-atlas/releases/tag/v2026.12.22) · [简体中文](./README.zh-CN.md)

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

Across 150 contigs, **403,773 of 461,620 predicted CDS (87.5%)** have at least one annotation from COG, KEGG Orthology, Gene Ontology, CAZy or Pfam. The total counts each CDS once, even when several sources annotate it.

- Annotations describe **predicted functions**. Establishing gene expression or enzyme activity requires experimental evidence.
- All 98 strains were screened against the same **Pfam** library. The atlas displays the best match for each of the 383,425 proteins with a hit (83.06% of all predicted proteins).
- **[MIC2](https://astudentx.github.io/syncom98-atlas/profiles/MIC2.html#functions)** now uses the April 2022 D13 assembly and its corresponding records. Protein lengths agree with the annotation table for all 2,988 CDS.
- The 98 representatives and their profile links are unchanged.

## Collection phylogeny

On 22 December 2026, we rebuilt the unrooted tree for the original 122 isolates with the D13 assembly of MIC2. The other 121 assemblies were unchanged. GTDB-Tk 2.8.0 with GTDB R232 produced a masked bac120 alignment of 5,010 amino acid positions. The alignment and the FastTree 2.2.0 tree matched the earlier files byte for byte, including branch lengths and reported support values. MIC2 and MIC3 remain sister tips.

The atlas displays the same 98 representative tips after pruning the full tree. The radial layout shows branching order, and the outer bars show genome size. Under **Download data**, select **Tree topology** for the cladogram or **Tree with branch lengths** for the unrooted tree with distances in expected substitutions per site. Pruning preserves distances between retained tips by adding lengths along collapsed paths. Both Newick files omit internal support values.

## Download data

On the homepage, select **Download data** for the strain catalog (TSV) and both 98-tip trees (Newick). Each strain profile offers a gene catalog (TSV), strain metadata (JSON) and four ZIP archives. [Open the ART1 download panel](https://astudentx.github.io/syncom98-atlas/profiles/ART1.html?files=1#overview).

| Archive suffix | Contents |
| --- | --- |
| `-genome.zip` | Genome assembly in FASTA format |
| `-proteins.zip` | Predicted protein sequences in FASTA format |
| `-features.zip` | Coding sequence, tRNA and rRNA features in GFF format |
| `-source.zip` | Functional annotation tables including the updated Pfam best matches |

[Release v2026.12.22](https://github.com/Astudentx/syncom98-atlas/releases/tag/v2026.12.22) contains all 392 archives and a [SHA-256 checksum list](https://github.com/Astudentx/syncom98-atlas/releases/download/v2026.12.22/SHA256SUMS.txt).

To browse offline, keep `index.html` and `profiles/` together and open `index.html` in a browser with JavaScript enabled. For offline downloads, save the ZIP files from the release in a folder named `release-assets` alongside the folder containing `index.html`.

## Referencing a strain

Include the strain ID, collection version, release tag and profile link, as in this example.

> SynCom98 Atlas. [*Arthrobacter nicotinovorans* ART1](https://astudentx.github.io/syncom98-atlas/profiles/ART1.html). SynCom98-R232, SysCom_261222, v2026.12.22.
