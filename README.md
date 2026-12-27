# Orchid ITS Sequence Analysis (Biopython + pandas + matplotlib)

## Overview
This project parses and analyzes the internal transcribed spacer (ITS) nucleotide sequences of orchids from `ls_orchid.fasta` using Biopython, pandas, and matplotlib. It computes sequence lengths, GC/AT content, and base composition frequencies, then visualizes their distributions.

## Biological Question
What are the length and GC-content characteristics of orchid ITS sequences in this dataset, and do they vary systematically across sequences?

## Dataset
- **Input file**: `ls_orchid.fasta` (standard Biopython tutorial dataset containing ~94 orchid ITS nucleotide sequences).

## Method
1. **Sequence Parsing (`Biopython`)**: Loaded all FASTA records using `Bio.SeqIO.parse("ls_orchid.fasta", "fasta")`.
2. **Feature Extraction**: For each sequence, calculated:
   - Total length (bp)
   - GC count and GC percentage (`gc_percent`)
   - AT count and AT percentage (`at_percent`)
   - Individual base frequencies (`a_percent`, `t_percent`, `g_percent`, `c_percent`)
   - Ambiguous base count (`n_count`)
3. **Data Organization (`pandas`)**: Compiled per-sequence metrics into a summary DataFrame (`results/orchid_summary.csv`) and computed descriptive statistics.
4. **Visualization (`matplotlib`)**:
   - Histograms of sequence length and GC content distributions with mean reference lines.
   - Bar chart of pooled mean base composition (A, T, G, C).
   - Scatter plot of GC content vs. sequence length with Pearson correlation.

## Key Findings
*(Fill in from your notebook output cells)*
- **Total sequences analyzed**: `[e.g., 94]`
- **Sequence length**: ranges from `[min]` to `[max]` bp (mean `[mean]` bp)
- **GC content**: ranges from `[min]%` to `[max]%` (mean `[mean]%`)
- **Mean base composition**: A `[..]%`, T `[..]%`, G `[..]%`, C `[..]%`
- **Length vs. GC correlation**: Pearson `r = [..]`

## Outputs
- `results/orchid_summary.csv` — Per-sequence length, GC%, AT%, individual base%, and N counts.
- `results/length_gc_distributions.png` — Histograms of length and GC content.
- `results/base_composition.png` — Pooled base frequency bar chart (if saved).

## Files in this Repository
- `orchid_analysis.ipynb` — Jupyter notebook containing the full analysis and plots.
- `ls_orchid.fasta` — Input nucleotide FASTA dataset.
- `results/orchid_summary.csv` — Summary metrics table.
- `results/length_gc_distributions.png` — Saved distribution figures.quences × 25 features dataset.
- `correlation_heatmap.png` — Annotated Pearson correlation heatmap.
- `pca_scatter.png` — 2D PCA projection of the 20 cytochrome c sequences.
