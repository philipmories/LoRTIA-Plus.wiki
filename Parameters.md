# Parameters

This page summarizes the most important LoRTIA-Plus parameters in a user-oriented way.

The parameters are grouped by function rather than by internal module name.

## 1. Adapter and transcript-end detection

These parameters control how LoRTIA-Plus recognizes transcript ends and adapter-supported read structure.

### `-5`, `--five_adapter`

Expected 5′ adapter sequence.

Use this when the library contains a defined 5′ adapter sequence, such as PacBio Iso-Seq or Oxford Nanopore cDNA libraries.

### `-3`, `--three_adapter`

Expected 3′ adapter sequence or poly(A)-like end pattern.

This parameter is especially important for transcript-end detection at the 3′ end.

### `--five_score`

Minimum alignment score required to accept the 5′ adapter.

Higher values make 5′ adapter detection more stringent.

### `--three_score`

Minimum alignment score required to accept the 3′ adapter.

Higher values make 3′ end detection more stringent.

### `--check_in_soft`

Number of nucleotides examined from the soft-clipped part of the read.

This controls how deeply LoRTIA-Plus searches for adapter sequence in the soft-clipped end.

### `--check_in_match`

Number of nucleotides examined from the mapped part adjacent to the alignment end.

This allows adapter-like sequence to be detected even when part of the adapter aligns to the genome.

### `--check_from_alignment`

Maximum allowed distance between the adapter and the alignment edge while still treating the adapter as correctly placed.

This is useful when a few inserted or miscalled bases occur between the adapter and the mapped region.

## 2. False exon and end-placement control

These parameters help suppress false end calls caused by adapter-like sequence aligning into the genome.

### `--first_exon`

Defines the region near the start of the mapped read where adapter-like sequence may indicate a false exon or mispositioned end.

### `--match_in_first`

Number of mapped nucleotides checked against the adapter in suspected false-exon cases.

Together with `--first_exon`, this parameter helps prevent adapter-derived artefacts from being interpreted as real transcript structure.

## 3. Direct RNA mode

### `--dRNA`

Enables Oxford Nanopore direct RNA processing mode.

In this mode, LoRTIA-Plus does not use standard 5′ adapter detection. Instead, it accepts the biologically consistent 5′ end and performs 3′ end quality control on the true 3′ end only.

Typical example:

```sh
LoRTIA --dRNA --check_in_soft 6 -3 AAAA --three_score 6 -s poisson -f True /path/to/alignments.sam /path/to/output_folder /path/to/reference.fasta
```

## 4. Template switching and intron artefact control

These parameters help filter suspicious transcript ends and problematic intron-like events.

### `--shs_for_ts`

Defines the short homologous sequence threshold used to flag potential template-switching artefacts.

Higher values make template-switching detection more conservative.

### `--insert_before_intron`

Defines the maximum allowed inserted sequence immediately before an intron.

This helps suppress suspicious intron-like events associated with chimeric or misprocessed reads.

## 5. Feature acceptance parameters

These parameters determine which candidate TSSs, TESs, and introns are accepted after raw detection.

### `--window`

Window size used to calculate local feature density and local average support.

### `--wobble`

Distance within which nearby TSS or TES positions are treated as the same local feature neighborhood.

This parameter is important both during end-feature selection and during merged TSS/TES handling.

### `--minimum`

Minimum number of supporting reads required for a feature to be accepted.

### `--ratio`

Minimum feature-to-coverage ratio required for a feature to be accepted.

### `--distance`

Distance from the feature position at which local coverage is measured.

### `--cov_sample`

Number of nucleotides over which local coverage is averaged.

Together, `--distance` and `--cov_sample` define how local coverage support is evaluated around a candidate feature.

## 6. Intron-specific filtering

These parameters are used when evaluating introns.

### `--intron_wobble`

Defines the donor/acceptor neighborhood within which nearby lower-support introns may be treated as sequencing-error derivatives of a stronger intron.

### `--rare_intron`

Defines how much rarer an intron may be than the dominant nearby intron before it is treated as an error-derived event.

These two parameters are mainly useful when the data are noisy and multiple slightly shifted introns are observed around a stronger splice junction.

## 7. Export of accepted features

These parameters affect final export of accepted TSS, TES, and intron annotations.

### `--significance`

Used during TSS and TES export to restrict output to statistically supported features.

This is typically used when generating accepted `tss.gff3` and `tes.gff3` files.

### `--force_consensus`

Used during intron export to retain only consensus splice-site classes.

This is useful when intron output should be limited to canonical splice signals.

## 8. Transcript reconstruction parameters

These parameters affect final transcript calling.

### `--gap`

Maximum non-annotated gap allowed in a read before the read is prevented from determining a transcript structure.

Larger values allow more tolerance for unannotated gaps.

### `--mintr_count`

Minimum number of full-length supporting reads required for a transcript isoform to be reported.

Higher values make transcript output more conservative.

### `--wobble` in transcript annotation

During transcript reconstruction, read ends are matched to accepted TSS and TES features within the specified wobble distance.

This controls how strictly read ends must agree with the accepted feature set.

## 9. Practical interpretation

The parameter groups above answer different biological and analytical questions.

- **Adapter and end-detection parameters** determine whether a read end can be trusted.
- **False exon and mapped-end parameters** help avoid adapter-derived misannotation.
- **Direct RNA mode** changes the end-detection logic for Oxford Nanopore direct RNA data.
- **Template-switching and intron artefact parameters** help remove suspicious events.
- **Feature acceptance parameters** determine whether candidate features become accepted annotations.
- **Intron-specific filtering parameters** help clean noisy intron calls.
- **Export parameters** define which accepted features are written into final feature GFF3 files.
- **Transcript reconstruction parameters** determine how strictly reads are assembled into final transcript isoforms.