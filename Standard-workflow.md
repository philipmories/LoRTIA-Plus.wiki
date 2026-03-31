# Standard workflow

The standard LoRTIA-Plus workflow is the recommended starting point for most users.

In this workflow, one aligned sample is processed together with a reference FASTA file. LoRTIA-Plus identifies transcript features, generates accepted TSS, TES, and intron annotations, and produces final transcript-level outputs for that sample.

## Input requirements

The standard workflow requires:

- an aligned `SAM` or `BAM` file
- a reference `FASTA` file
- an output directory

The alignment can be produced by any mapper. If `minimap2` is used, it is recommended to use the `-Y` option or to remove secondary alignments before running LoRTIA-Plus.

## Standard command structure

The standard entry point is the top-level `LoRTIA` wrapper:

```sh
LoRTIA [options] /path/to/alignments.sam /path/to/output_folder /path/to/reference.fasta
```

## Recommended example commands

### Default TeloPrime / cap-selected cDNA

Use this when the default adapter settings are appropriate:

```sh
LoRTIA -s poisson -f True /path/to/alignments.sam /path/to/output_folder /path/to/reference.fasta
```

### PacBio Iso-Seq

Use this when the input library was prepared with PacBio Iso-Seq adapters:

```sh
LoRTIA -5 AGAGTACATGGG --five_score 16 --check_in_soft 15 -3 AAAAAAAAAAAAAAA --three_score 18 -s poisson -f True /path/to/alignments.sam /path/to/output_folder /path/to/reference.fasta
```

### Oxford Nanopore cDNA

Use this when the input library was prepared with standard Oxford Nanopore cDNA adapters:

```sh
LoRTIA -5 TGCCATTAGGCCGGG --five_score 16 --check_in_soft 15 -3 AAAAAAAAAAAAAAA --three_score 16 -s poisson -f True /path/to/alignments.sam /path/to/output_folder /path/to/reference.fasta
```

### Oxford Nanopore direct RNA

Use this for Oxford Nanopore direct RNA sequencing:

```sh
LoRTIA --dRNA --check_in_soft 6 -3 AAAA --three_score 6 -s poisson -f True /path/to/alignments.sam /path/to/output_folder /path/to/reference.fasta
```

In `--dRNA` mode, LoRTIA-Plus does not use conventional 5′ adapter detection. Instead, it accepts the biologically consistent 5′ end and performs 3′ end quality control on the true 3′ end only.

## What the standard workflow does

A standard single-sample run performs the complete normal analysis for one sample.

In practical terms, this means that the workflow:

- processes the aligned reads
- evaluates transcript ends
- detects candidate TSS, TES, and intron positions
- filters features to generate accepted annotations
- creates accepted `tss`, `tes`, and `intron` GFF3 files
- reconstructs transcript isoforms for the sample

For most users, this standard workflow is all that is needed for per-sample transcript annotation.

## What you get at the end

A successful standard run produces:

- processed BAM outputs
- coverage tables
- accepted TSS, TES, and intron GFF3 files
- final transcript annotation outputs

The exact output files are described in detail on the [Outputs](Outputs) page.

## When to use the merged-feature workflow instead

The standard workflow is intended for single-sample analysis.

If you want to build a shared accepted TSS, TES, and intron feature set across multiple samples and then annotate transcripts against that shared feature set, use the [Merged feature workflow](Merged-feature-workflow) instead.