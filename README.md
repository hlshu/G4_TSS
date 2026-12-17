# G4_TSS
This repository contains genomic coordinates of transcription start sites (TSSs) identified from csRNA-seq data in K562, HepG2 and HEK293T cells, together with G-quadruplex (G4) regions identified in HEK293T cells. All genomic coordinates are based on the human reference genome assembly **hg19**.

## Files
**TSS files:**
- `K562_TSS.bed`: Genomic coordinates of identified TSSs in K562 cells.
- `HepG2_TSS.bed`: Genomic coordinates of identified TSSs in HepG2 cells.
- `HEK293T_TSS.bed`: Genomic coordinates of identified TSSs in HEK293T cells.

**G4 file:**
- `293TConsensusPeaks.bed`: Genomic coordinates of consensus G4 peak regions identified in HEK293T cells.

## File Format
All files are provided in BED format.

**TSS BED files** contain 6 columns, representing:
1. Chromosome
2. Start position
3. End position
4. TSS ID
5. Score
6. Strand

**G4 BED file** contains 6 columns, representing:
1. Chromosome
2. Start position
3. End position
4. G4 ID
5. −1 × log10(P-value)
6. Strand

## Data Sources
The TSS coordinates were derived from csRNA-seq datasets obtained from the Gene Expression Omnibus (GEO) under accession numbers GSE199431 and GSE135498.
The HEK293T G4 data were derived from GEO accession number GSE178668. Raw sequencing data were processed following the original study's analytical workflow.

## Usage
These BED files can be downloaded and used for genomic analyses involving G4 distribution, transcription initiation and their associations with transcription factor occupancy.

## Citation
If you use these data, please cite the corresponding publication.

## Contact
huilingshu@seu.edu.cn
