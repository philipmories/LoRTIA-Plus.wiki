# Merged feature workflow

The merged feature workflow is used when multiple samples should contribute to a shared accepted set of TSSs, TESs, and introns.

This workflow is useful when transcript annotation should be performed against a common cross-sample feature definition rather than against the accepted feature set of a single sample.

## Overview

The merged feature workflow has five main steps:

1. run the standard LoRTIA-Plus workflow on each sample separately
2. collect the resulting sample prefixes
3. write those sample prefixes into `listfile.txt`
4. merge TSS, TES, and intron features across samples with `Sum_gffs.py`
5. use the merged accepted feature set for transcript annotation with `Transcript_Annotator.py`

## Step 1. Run each sample separately

Each sample must first be processed with the normal single-sample LoRTIA-Plus workflow.

Each run produces one **sample prefix**.

Examples of sample prefixes:

```text
/path/to/run1/sampleA
/path/to/run2/sampleB
/path/to/run3/sampleC
```

These sample prefixes are the basis of the merged workflow.

## Step 2. Create `listfile.txt`

`Sum_gffs.py` works from a list of **sample prefixes**.

This is important:

**`listfile.txt` must contain sample prefixes, not explicit file names.**

Correct example:

```text
/path/to/run1/sampleA
/path/to/run2/sampleB
/path/to/run3/sampleC
```

Incorrect examples:

```text
/path/to/run1/sampleA_tss.gff3
/path/to/run2/sampleB_tes.gff3
/path/to/run3/sampleC_tr.gff3
```

Each prefix in `listfile.txt` is used by `Sum_gffs.py` to find the corresponding feature GFF3 files for that sample.

## Step 3. Merge features with `Sum_gffs.py`

Run `Sum_gffs.py` separately for TSSs, TESs, and introns.

### Merge TSSs

```sh
python3 Sum_gffs.py -b 10 listfile.txt /path/to/merged_output tss
```

### Merge TESs

```sh
python3 Sum_gffs.py -b 10 listfile.txt /path/to/merged_output tes
```

### Merge introns

```sh
python3 Sum_gffs.py listfile.txt /path/to/merged_output intron
```

## What `Sum_gffs.py` does

`Sum_gffs.py` reads the feature GFF3 files belonging to each sample prefix listed in `listfile.txt` and summarizes them across samples.

For TSSs and TESs, nearby features within the `--wobble` window are treated as the same feature.

For introns, this wobble-based merging is not applied in the same way.

The output is written into the selected output directory as merged text tables:

- `/path/to/merged_output/tss.txt`
- `/path/to/merged_output/tes.txt`
- `/path/to/merged_output/intron.txt`

These merged tables summarize how strongly each feature is supported across the listed samples.

## Step 4. Create merged accepted feature GFF3 files

The merged `tss.txt`, `tes.txt`, and `intron.txt` tables are then converted into a merged accepted feature set.

In practical terms, this means creating:

- `MERGED_PREFIX_tss.gff3`
- `MERGED_PREFIX_tes.gff3`
- `MERGED_PREFIX_intron.gff3`

At this stage, the merged feature tables are turned into the final shared accepted feature annotations that will be used for transcript reconstruction.

This is also the stage where merged feature acceptance can be controlled in your workflow, for example by deciding how many samples must support a given TSS, TES, or intron before it is accepted.

## Step 5. Run `Transcript_Annotator.py` with the merged feature set

`Transcript_Annotator.py` does not take separate TSS, TES, and intron file names on the command line.

Instead, it expects a single **gff_prefix**.

This is important:

**`Transcript_Annotator.py` expects a `gff_prefix`, not separate TSS/TES/intron file names.**

If the merged feature prefix is:

```text
/path/to/merged_output/merged
```

then `Transcript_Annotator.py` automatically expects:

- `/path/to/merged_output/merged_tss.gff3`
- `/path/to/merged_output/merged_tes.gff3`
- `/path/to/merged_output/merged_intron.gff3`

### Example

```sh
python3 Transcript_Annotator.py \
  /path/to/sample1_output/sample1_stranded_only.bam \
  /path/to/merged_output/merged \
  /path/to/sample1_output/sample1_merged_tr \
  --wobble 10 \
  --gap 1000 \
  --mintr_count 1
```

## Input concepts

The merged workflow uses three different prefix concepts.

### Sample prefix

This is the prefix created by a normal single-sample LoRTIA-Plus run.

Example:

```text
/path/to/run1/sampleA
```

### Merged output directory

This is the directory where `Sum_gffs.py` writes the merged text tables.

Example:

```text
/path/to/merged_output
```

### GFF prefix

This is the shared prefix used by the merged accepted feature GFF3 files.

Example:

```text
/path/to/merged_output/merged
```

From this prefix, the following files are expected:

- `merged_tss.gff3`
- `merged_tes.gff3`
- `merged_intron.gff3`

## Summary

The merged feature workflow can be summarized as follows:

1. run each sample separately with the standard LoRTIA-Plus workflow
2. collect the resulting **sample prefixes**
3. write those prefixes into `listfile.txt`
4. run `Sum_gffs.py` separately for `tss`, `tes`, and `intron`
5. obtain merged text tables in the selected output directory
6. convert the merged tables into accepted merged feature GFF3 files
7. run `Transcript_Annotator.py` using the merged **gff_prefix**

This workflow makes it possible to annotate transcripts against a shared cross-sample feature universe.