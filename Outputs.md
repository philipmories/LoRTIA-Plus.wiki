# Outputs

For an input alignment such as:

```text
/path/to/output_folder/sample1.sam
```

the internal sample prefix becomes:

```text
/path/to/output_folder/sample1
```

All standard output files are built from this **sample prefix**.

## Main output groups

A standard single-sample LoRTIA-Plus run produces the following types of outputs:

- processed BAM files
- coverage tables
- raw feature count tables
- accepted feature GFF3 files
- final transcript annotation files

## 1. Processed BAM files

### `PREFIX_out_sorted.bam`

This is the processed BAM generated during the standard run.

It contains the alignments after transcript-end evaluation, strand-aware processing, and intron tagging.

### `PREFIX_stranded_only.bam`

This BAM contains the reads used for stranded downstream transcript annotation.

This is the preferred BAM for transcript reconstruction and for downstream re-annotation workflows.

## 2. Coverage tables

The standard run also produces coverage tables used during feature statistics calculation:

- `PREFIX_out_pluscov.tsv`
- `PREFIX_out_minuscov.tsv`
- `PREFIX_out_allcov.tsv`

### `PREFIX_out_pluscov.tsv`

Coverage table for the plus strand.

### `PREFIX_out_minuscov.tsv`

Coverage table for the minus strand.

### `PREFIX_out_allcov.tsv`

Coverage table for all reads.

These files are used internally to evaluate the local support of TSSs, TESs, and introns.

## 3. Raw feature count tables

The pipeline also creates raw candidate feature count tables:

- `PREFIX_l3.tsv`
- `PREFIX_r3.tsv`
- `PREFIX_l5.tsv`
- `PREFIX_r5.tsv`
- `PREFIX_in.tsv`

These files contain candidate transcript-feature positions and their support counts before final accepted-feature export.

### End-feature tables

- `PREFIX_l3.tsv`
- `PREFIX_r3.tsv`
- `PREFIX_l5.tsv`
- `PREFIX_r5.tsv`

These tables represent candidate transcript-end positions detected from the alignment data.

### Intron table

- `PREFIX_in.tsv`

This table contains candidate intron positions detected from the alignment data.

## 4. Accepted feature GFF3 files

After feature filtering and qualification, LoRTIA-Plus generates the accepted feature annotation files:

- `PREFIX_tss.gff3`
- `PREFIX_tes.gff3`
- `PREFIX_intron.gff3`

These are the main accepted feature outputs for the sample.

### `PREFIX_tss.gff3`

Contains accepted transcription start site annotations.

### `PREFIX_tes.gff3`

Contains accepted transcription end site annotations.

### `PREFIX_intron.gff3`

Contains accepted intron annotations.

These three files are especially important because they define the accepted feature set for the sample.

## 5. Final transcript annotation outputs

The final transcript reconstruction step produces:

- `PREFIX_tr.bam`
- `PREFIX_tr.gff3`
- `PREFIX_tr.tsv`

### `PREFIX_tr.bam`

Transcript-annotated BAM output.

### `PREFIX_tr.gff3`

Final transcript annotation in GFF3 format.

### `PREFIX_tr.tsv`

Tabular transcript summary output.

These files represent the final transcript-level results of the standard single-sample workflow.

## Example

If the sample prefix is:

```text
/path/to/output_folder/sample1
```

then typical output files are:

- `/path/to/output_folder/sample1_out_sorted.bam`
- `/path/to/output_folder/sample1_stranded_only.bam`
- `/path/to/output_folder/sample1_out_pluscov.tsv`
- `/path/to/output_folder/sample1_out_minuscov.tsv`
- `/path/to/output_folder/sample1_out_allcov.tsv`
- `/path/to/output_folder/sample1_l3.tsv`
- `/path/to/output_folder/sample1_r3.tsv`
- `/path/to/output_folder/sample1_l5.tsv`
- `/path/to/output_folder/sample1_r5.tsv`
- `/path/to/output_folder/sample1_in.tsv`
- `/path/to/output_folder/sample1_tss.gff3`
- `/path/to/output_folder/sample1_tes.gff3`
- `/path/to/output_folder/sample1_intron.gff3`
- `/path/to/output_folder/sample1_tr.bam`
- `/path/to/output_folder/sample1_tr.gff3`
- `/path/to/output_folder/sample1_tr.tsv`

## Notes

The accepted feature files:

- `PREFIX_tss.gff3`
- `PREFIX_tes.gff3`
- `PREFIX_intron.gff3`

can be used directly for sample-specific transcript annotation.

Alternatively, features from multiple samples can be merged in the merged-feature workflow, where `listfile.txt` contains **sample prefixes** and the merged accepted feature set is later used for transcript annotation against a shared feature definition.