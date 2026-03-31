# LoRTIA-Plus

LoRTIA-Plus is an extended version of the original LoRTIA toolkit for the annotation of transcription start sites (TSS), transcription end sites (TES), introns, and transcript isoforms from long-read RNA sequencing data.

LoRTIA-Plus supports standard cDNA-based long-read RNA sequencing workflows as well as Oxford Nanopore direct RNA sequencing. A standard single-sample run produces accepted TSS, TES, and intron annotations together with final transcript annotations. In addition to single-sample analysis, LoRTIA-Plus also supports a multi-sample workflow in which transcript features are merged across samples and then reused for transcript annotation against a shared accepted feature set.

This wiki is organized around normal user workflows rather than internal module structure.

## Contents

- [Standard workflow](Standard-workflow)
- [Outputs](Outputs)
- [Merged feature workflow](Merged-feature-workflow)
- [Parameters](Parameters)

## What LoRTIA-Plus does

LoRTIA-Plus can be used to:

- identify transcript start sites
- identify transcript end sites
- detect introns
- reconstruct transcript isoforms
- compare transcript features across multiple samples
- re-annotate transcripts against a merged accepted feature set

## Main usage modes

### 1. Standard single-sample workflow

This is the normal starting point for most users.

You run `LoRTIA` on one aligned sample together with a reference FASTA file. The pipeline processes the alignment, identifies transcript features, generates accepted TSS, TES, and intron annotations, and produces transcript-level outputs for that sample.

See: [Standard workflow](Standard-workflow)

### 2. Multi-sample merged-feature workflow

This workflow is useful when multiple samples should be summarized into a shared feature set.

In this mode, each sample is first processed separately with the standard workflow. The resulting sample prefixes are then listed in `listfile.txt` and merged with `Sum_gffs.py` to create a common TSS, TES, and intron feature set. These merged accepted features can then be used for transcript annotation with a shared cross-sample feature definition.

See: [Merged feature workflow](Merged-feature-workflow)

## Notes

LoRTIA-Plus is based on the original LoRTIA toolkit developed by Zsolt Balázs.

Compared with the original workflow, LoRTIA-Plus includes support for Oxford Nanopore direct RNA sequencing and updated transcript annotation implementation.