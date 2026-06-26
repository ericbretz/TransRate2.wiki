<h2><img src="https://i.imgur.com/3UA4xwp.png" width="20" align="top">&ensp;Score and Components</h2>

| Score Component | Description |
|---|---|
| `sCnuc` | The proportion of nucleotides in the mapped reads that are the same as those in the assembled contig.|
| `sCcov` | The proportion of nucleotides in the contig that have no supporting read data|
| `sCord` | The extent to which the order of the bases in the contig are correct by analyzing the pairing information in the mapped reads|
| `sCseg` | The probability that the coverage depth of the transcript is univariate|
| `Assembly Score` | Harmonic mean of all per-contig scores × (`good_reads / total_reads`). Ranges 0–1; higher is better. |
| `Contig Score` | **Paired-end:** `sCnuc × sCcov × sCord × sCseg`. **Single-end:** `sCnuc × sCcov`. Floored at 0.01. Ranges 0–1; higher is better. |

---

<h2><img src="https://i.imgur.com/3UA4xwp.png" width="20" align="top">&ensp;assembly.csv</h2>

One row per assembly. Reference columns are appended when `--reference` is provided.

### Assembly statistics (all modes)

| Column | Description |
|---|---|
| `assembly` | Assembly filename (base name). |
| `nSeqs` | Total number of contigs in the assembly. |
| `bases` | Total number of bases across all contigs. |
| `smallest` | Length of the shortest contig (bp). |
| `largest` | Length of the longest contig (bp). |
| `meanLength` | Mean contig length (bp). |
| `medianLength` | Median contig length (bp). |
| `stdLength` | Standard deviation of contig lengths (bp). |
| `nUnder200` | Number of contigs shorter than 200 bp. |
| `nOver1k` | Number of contigs longer than 1000 bp. |
| `nOver10k` | Number of contigs longer than 10000 bp. |
| `nWithOrf` | Number of contigs containing an ORF longer than 149 codons. |
| `meanOrfPercent` | Mean percentage of contig length covered by its longest ORF. |
| `n90` | N90 statistic — the length of the shortest contig in the set of longest contigs that together span 90% of total assembly bases. |
| `n70` | same logic at 70% of total bases. |
| `n50` | same logic at 50% of total bases. |
| `n30` | same logic at 30% of total bases. |
| `n10` | same logic at 10% of total bases. |
| `gcCount` | Total count of G and C bases across all contigs. |
| `pGC` | Proportion of all bases that are G or C. |
| `basesN` | Total count of ambiguous N bases across all contigs. |
| `pN` | Proportion of all bases that are N. |
| `fragments` | Total number of input read fragments (reads). |
| `fragmentsMapped` | Number of reads that aligned to the assembly. |
| `pFragmentsMapped` | Proportion of input reads that mapped. |
| `softclipped` | Total number of reads across all contigs that contain at least one soft-clipped base. |
| `pSoftclipped` | Proportion of all input reads that contain at least one soft-clipped base. |
| `basesUncovered` | Total number of assembly bases with zero read depth across all contigs. |
| `pBasesUncovered` | Proportion of all assembly bases with zero coverage. |
| `contigsUncovBase` | Number of contigs that have at least one base with zero read depth. |
| `pContigsUncovbase` | Proportion of contigs with at least one uncovered base. |
| `contigsUncovered` | Number of contigs with zero estimated coverage from Salmon. |
| `pContigsUncovered` | Proportion of contigs with zero Salmon coverage. |
| `contigsLowcovered` | Number of contigs with Salmon-estimated coverage between 1-9. |
| `pContigsLowcovered` | Proportion of contigs with low coverage. |
| `bothMapped` | Number of read pairs where both mates aligned to the same contig. |
| `goodMappings` | Number of read pairs where both mates map to the same contig within an expected distance. |
| `pGoodMappings` | Proportion of all input reads that are good mappings. |
| `badMappings` | Number of mapped read pairs that are NOT within the expected distance. |
| `potentialBridges` | Number of read pairs where the two mates map to different contigs. |
| `contigsSegmented` | Number of contigs whose Bayesian segmentation probability `pNotSegmented` is below 0.5. |
| `pContigsSegmented` | Proportion of contigs that are flagged as segmented. |
| `goodContigs` | Number of contigs whose per-contig score is above the `cutoff` threshold. Written to `good.<assembly>.fa`. |
| `badContigs` | Number of contigs whose per-contig score is at or below the `cutoff` threshold. Written to `bad.<assembly>.fa`. |
| `cutoff` | The per-contig score threshold used to classify good vs bad contigs. |
| `weighted` | TPM-weighted mean per-contig score × overall read support fraction. |
| `score` | Overall assembly score: harmonic mean of all per-contig scores × (`good_reads / total_reads`). |
| `optimalScore` | The assembly score achieved when all contigs scoring at or below `cutoff` are excluded. |

<h2><img src="https://i.imgur.com/3UA4xwp.png" width="20" align="top">Reference comparison statistics (--reference)</h2>

| Column | Description |
|---|---|
| `CRBBhits` | Total number of assembly contigs submitted for CRBB. |
| `nContigsWithCRBB` | Number of assembly contigs that have at least one CRBB hit to the reference. 
| `pContigsWithCRBB` | Proportion of assembly contigs with a CRBB hit. |
| `nRefsWithCRBB` | Number of reference sequences that have at least one CRBB hit from the assembly. |
| `pRefsWithCRBB` | Proportion of reference sequences with a CRBB hit. |
| `rbhPerReference` | Mean number of CRBB hits per reference sequence. |
| `cov25` | Number of reference sequences whose aligned span is ≥ 25% of their length. |
| `pCov25` | Proportion of reference sequences with ≥ 25% coverage. |
| `cov50` | Number of reference sequences with ≥ 50% coverage. |
| `pCov50` | Proportion of reference sequences with ≥ 50% coverage. |
| `cov75` | Number of reference sequences with ≥ 75% coverage. |
| `pCov75` | Proportion of reference sequences with ≥ 75% coverage. |
| `cov85` | Number of reference sequences with ≥ 85% coverage. |
| `pCov85` | Proportion of reference sequences with ≥ 85% coverage. |
| `cov95` | Number of reference sequences with ≥ 95% coverage. |
| `pCov95` | Proportion of reference sequences with ≥ 95% coverage. |
| `referenceCoverage` | Mean per-base coverage fraction across all reference sequences that have at least one CRBB hit. |

---

<h2><img src="https://i.imgur.com/3UA4xwp.png" width="20" align="top">&ensp;assembly.contigs.csv</h2>

One row per contig

<h2>Per-contig base statistics</h2>

| Column | Description |
|---|---|
| `name` | Contig ID. |
| `length` | Contig length in bp. |
| `fragments` | Number of reads that aligned to this contig. |
| `gcCount` | Number of G and C bases in the contig. |
| `pGC` | Proportion of bases that are G or C. |
| `basesUncovered` | Number of bases on this contig with zero read depth. |
| `pBasesCovered` | Proportion of contig bases covered by at least one read. |
| `orfLength` | Length in codons of the longest ORF found on either strand of the contig. |
| `pSeqTrue` | Mean per-read CIGAR nucleotide accuracy for all reads mapped to this contig. |
| `softclipped` | Number of reads on this contig that contain at least one soft-clipped base. |
| `pSoftclipped` | Proportion of reads on this contig that have at least one soft-clipped base. |
| `effLength` | Effective length of the contig as estimated by Salmon. |
| `effCount` | Effective read count for this contig from Salmon. |
| `tpm` | Transcripts per million from Salmon. |
| `coverage` | Estimated read depth. |
| `sCnuc` | The proportion of nucleotides in the mapped reads that are the same as those in the assembled contig.|
| `sCcov` | The proportion of nucleotides in the contig that have no supporting read data|
| `sCord` | The extent to which the order of the bases in the contig are correct by analyzing the pairing information in the mapped reads|
| `sCseg` | The probability that the coverage depth of the transcript is univariate|
| `score` | Per-contig quality score. **Paired-end:** `sCnuc × sCcov × sCord × sCseg`. **Single-end:** `sCnuc × sCcov`. Floored at 0.01. Ranges 0–1; higher is better. |

---

<h2><img src="https://i.imgur.com/3UA4xwp.png" width="20" align="top">&ensp;assembly_score_optimisation.csv</h2>

| Column | Description |
|---|---|
| `cutoff` | Per-contig score threshold tested. Contigs with a score at or below this value were excluded from the score calculation for this row. The threshold that produces the highest `score` becomes the `cutoff` value in `assembly.csv`. |
| `score` | Assembly score (harmonic mean of remaining contig scores × read support) achieved when contigs at or below `cutoff` are excluded. The maximum value across all rows becomes `optimalScore` in `assembly.csv`. |
