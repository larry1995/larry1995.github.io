---
title: "Method note: ambient RNA correction changed which genes were 'differentially expressed'"
date: 2026-03-02
draft: true
tags: ["method-note", "scRNA-seq", "ambient-RNA", "differential-expression"]
categories: ["Research Notes"]
summary: "A short note documenting a case where running ambient-RNA decontamination before differential expression flipped several of our top hits. Saved here so I remember to always check."
ShowToc: false
---

Short note, mostly for my own records.

We had an aging vs. young scRNA-seq comparison where one of the top
"upregulated with age" genes in our beta-cell cluster was a classic
high-expression marker of a *different*, very abundant neighboring cell type.
That's a textbook fingerprint of ambient RNA contamination — soup from lysed
cells getting counted in every droplet — not real biology.

## What I did

I re-ran the count matrix through an ambient-RNA correction step (the SoupX /
`decontX`-style approach; the exact tool and version should be recorded before
publishing this draft) **before** redoing the differential expression, instead
of working from the raw counts.

```r
# illustrative, R-flavored pseudocode
soup      <- estimate_contamination(raw_counts, clusters)
corrected <- adjust_counts(soup)
```

## What changed

- Of our original top-20 "age-up" genes in beta cells,
  **several** dropped out entirely after correction — they were soup.
- A couple of genuinely cell-intrinsic genes that had been ranked lower
  **moved up** the list, because the contamination had been diluting their
  apparent specificity.
- The overall *direction* of the biology held, which was reassuring. But the
  headline gene list — the one that would have gone in a figure — was materially
  different.

## The takeaway I keep relearning

If your top differential hit is a famous marker of the most abundant cell type
*next door*, suspect the soup before you write the discussion section. Ambient
correction isn't always necessary, but it costs an hour and can save you from
building a story on an artifact.

I'm now running it as a default QC step on any dataset with strongly imbalanced
cluster sizes, which in aging tissue is basically all of them.

*Filed under things-I-will-forget-and-this-post-is-the-reminder.*
