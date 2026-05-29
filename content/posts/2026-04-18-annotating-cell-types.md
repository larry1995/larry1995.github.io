---
title: "Annotating cell types in an aging scRNA-seq dataset without losing your mind"
date: 2026-04-18
draft: false
tags: ["scRNA-seq", "scanpy", "cell-annotation", "aging", "tutorial"]
categories: ["Bioinformatics", "How-to"]
summary: "A practical, opinionated walkthrough from a raw count matrix to confidently labeled cell types in an aging tissue dataset — and why marker-gene dotplots are still your best friend."
ShowToc: true
TocOpen: false
---

Cell-type annotation is the part of a single-cell project where everyone nods
confidently in the meeting and then quietly panics at their desk. This is the
workflow I actually use, written down so I stop reinventing it every project.

> All gene names, cluster numbers, and thresholds below are illustrative
> placeholders. Tune them to your data.

## 0. Assume nothing about your QC

Before annotation, I re-check QC even on a dataset someone hands me as "already
cleaned." In aging tissue this matters more than usual: a high mitochondrial
fraction can be a real biological signal (stressed, dying cells are
interesting!) rather than only a technical artifact, so I don't blindly
threshold it away.

```python
import scanpy as sc

adata = sc.read_h5ad("data/aging_pancreas_raw.h5ad")

sc.pp.calculate_qc_metrics(
    adata, qc_vars=["mt"], inplace=True, percent_top=None
)

# Look before you leap — plot, don't just filter
sc.pl.violin(
    adata,
    ["n_genes_by_counts", "total_counts", "pct_counts_mt"],
    jitter=0.4, multi_panel=True,
)
```

If a high-mito population forms its own clean cluster, I keep it and label it
(e.g. `stressed/low-quality`) rather than deleting it upstream. You can always
exclude it later for downstream analysis, but you can't recover a cell you threw
away.

## 1. Standard preprocessing, nothing fancy

```python
sc.pp.normalize_total(adata, target_sum=1e4)
sc.pp.log1p(adata)
sc.pp.highly_variable_genes(adata, n_top_genes=2000, flavor="seurat_v3")
adata.raw = adata
adata = adata[:, adata.var.highly_variable]
sc.pp.scale(adata, max_value=10)
sc.tl.pca(adata, n_comps=50)
```

One quiet pitfall: if you scale **after** subsetting to HVGs, your `.raw` still
holds all genes — which is exactly what you want for plotting markers later.
Keep that `adata.raw = adata` line.

## 2. Neighbors, clusters, and resisting over-clustering

```python
sc.pp.neighbors(adata, n_neighbors=15, n_pcs=30)
sc.tl.leiden(adata, resolution=0.5)
sc.tl.umap(adata)
sc.pl.umap(adata, color="leiden", legend_loc="on data")
```

The temptation is to crank `resolution` until every wiggle becomes a cluster.
Don't. Start low (0.3–0.5), annotate confidently, and only split a cluster when
you have a *marker-based reason* to believe it's two cell types rather than one
cell type in two states. Aging datasets are full of intermediate states that
look like new clusters but are really the same population sliding along a
trajectory.

## 3. Markers first, references second

I annotate in two passes. First, the boring, reliable one: known marker genes
plotted as a dotplot.

```python
marker_genes = {
    "Beta": ["Ins1", "Ins2", "Mafa"],          # placeholders
    "Alpha": ["Gcg", "Arx"],
    "Delta": ["Sst"],
    "Endothelial": ["Pecam1", "Cdh5"],
    "Immune": ["Ptprc"],
}
sc.pl.dotplot(adata, marker_genes, groupby="leiden", standard_scale="var")
```

A dotplot does two things at once: dot *size* tells you what fraction of the
cluster expresses the gene, and *color* tells you how strongly. A marker that's
bright but only in 10% of the cluster is a warning sign, not a label.

Only **after** I have a hand-curated guess do I bring in an automated
reference-based tool (CellTypist, SingleR, or label transfer from a published
atlas) as a *second opinion*. When the automated call and my dotplot call
disagree, that disagreement is the most informative thing in the whole analysis
— it's usually pointing at a doublet, an ambient-RNA artifact, or a genuinely
novel state.

## 4. Write the labels down where they survive

```python
cluster_to_celltype = {
    "0": "Beta",
    "1": "Alpha",
    "2": "Endothelial",
    "3": "Immune",
    # ...
}
adata.obs["cell_type"] = (
    adata.obs["leiden"].map(cluster_to_celltype).astype("category")
)
adata.write("data/aging_pancreas_annotated.h5ad")
```

Put the mapping dict in version control, not in a notebook cell you'll lose. Six
weeks from now, "why is cluster 7 labeled Delta?" should have an answer you can
`git blame`.

## The actual lesson

Annotation isn't a function call, it's an argument you're having with your data.
The tools give you evidence; *you* decide what's a cell type. Write down your
reasoning, keep the ambiguous clusters labeled honestly (`unknown` is a
perfectly respectable label), and your future self — and your reviewers — will
thank you.

*Questions or corrections? Reach me via the [contact](/about/#contact) section.*
