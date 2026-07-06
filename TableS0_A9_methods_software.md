# TableS0 — Metody i oprogramowanie (pipeline A9)

## 1. Basecalling i przygotowanie odczytów

| Krok | Narzędzie | Wersja | Język | Środowisko | Komenda (przykład) | Wejście | Wyjście | Uwagi |
|------|-----------|--------|-------|------------|-------------------|---------|---------|-------|
| 1.1 | Dorado | 1.4.0 | C++ | system (tools/dorado-1.4.0) | `dorado basecaller <model> pod5/ > basecalls.bam` | pod5/ | A9_basecalls_merged.bam | High-accuracy (HAC) model; POD5 → BAM; wiele flow cells scalonych |
| 1.2 | samtools | 1.23 | C | serratia-ont | `samtools fastq A9_basecalls_merged.bam \| gzip > A9.fastq.gz` | A9_basecalls_merged.bam | A9.fastq.gz | Konwersja BAM → FASTQ |
| 1.3 | samtools | 1.23 | C | serratia-ont | `samtools view -H ... \| collapseRG \| samtools view -b` | A9_basecalls_merged.bam | A9_basecalls_merged.collapseRG.bam | Scalenie read-group tags przed polishingiem |

## 2. Filtracja odczytów

| Krok | Narzędzie | Wersja | Język | Środowisko | Komenda (przykład) | Wejście | Wyjście | Uwagi |
|------|-----------|--------|-------|------------|-------------------|---------|---------|-------|
| 2.1 | Filtlong | 0.3.1 | C++ | serratia-ont | `filtlong --min_length 1000 A9.fastq.gz \| gzip > A9.min1kb.fastq.gz` | A9.fastq.gz | A9.min1kb.fastq.gz | Min 1000 bp; usunięto krótkie / niskojakościowe odczyty |

## 3. Asemblacja de novo

| Krok | Narzędzie | Wersja | Język | Środowisko | Komenda (przykład) | Wejście | Wyjście | Uwagi |
|------|-----------|--------|-------|------------|-------------------|---------|---------|-------|
| 3.1 | Flye | 2.9.6-b1802 | Python / C++ | serratia-ont | `flye --nano-hq A9.min1kb.fastq.gz --out-dir 03_flye --threads 6 --genome-size 5m` | A9.min1kb.fastq.gz | assembly.fasta, assembly_info.txt | Tryb `--nano-hq` dla odczytów ONT HAC; odzyskano pojedynczy kolisty chromosom |

## 4. Polishing

| Krok | Narzędzie | Wersja | Język | Środowisko | Komenda (przykład) | Wejście | Wyjście | Uwagi |
|------|-----------|--------|-------|------------|-------------------|---------|---------|-------|
| 4.1 | minimap2 | 2.30 | C | serratia-ont | `minimap2 -ax map-ont assembly.fasta reads.fastq.gz > A9_vs_flye.paf` | assembly.fasta, reads.fastq.gz | A9_vs_flye.paf | Format PAF wymagany przez Racon |
| 4.2 | Racon | 1.5.0 | C++ | serratia-ont | `racon reads.fastq.gz A9_vs_flye.paf assembly.fasta > A9.racon1.fasta` | reads.fastq.gz, .paf, assembly.fasta | A9.racon1.fasta | 1 runda polishingu Racon |
| 4.3 | minimap2 | 2.30 | C | serratia-ont | `minimap2 -ax map-ont A9.racon1.fasta reads.fastq.gz \| samtools sort > sorted.bam` | A9.racon1.fasta, basecalls BAM | A9_vs_racon1.sorted.bam | Posortowany + zindeksowany BAM dla Dorado polish |
| 4.4 | Dorado (polish) | 1.4.0 | C++ | system (tools/dorado-1.4.0) | `dorado polish A9.racon1.fasta A9_vs_racon1.sorted.bam > A9.dorado1.fasta` | A9.racon1.fasta, .bam | A9.dorado1.fasta | Sieci neuronowe; finalna asemblacja używana downstream |
| 4.5 | samtools | 1.23 | C | serratia-ont | `samtools sort ... \| samtools index` | *.bam | *.sorted.bam, *.bai | Używane na wielu etapach polishingu |

## 5. Kontrola jakości asemblacji

| Krok | Narzędzie | Wersja | Język | Środowisko | Komenda (przykład) | Wejście | Wyjście | Uwagi |
|------|-----------|--------|-------|------------|-------------------|---------|---------|-------|
| 5.1 | QUAST | 5.3.0 | Python | serratia-ont | `quast.py -o quast_A9 A9.final.fasta` | A9.final.fasta | report.txt | N50, GC%, liczba contigów, N/100 kbp |
| 5.2 | samtools flagstat | 1.23 | C | serratia-ont | `samtools flagstat alignment.bam > flagstat.txt` | sorted.bam | flagstat.txt | 93.15% primary mapped reads |
| 5.3 | seqkit | 2.13.0 | Go | serratia-ont | `seqkit stats *.fasta` | *.fasta | stdout | Weryfikacja długości contigów na każdym etapie |

## 6. Adnotacja strukturalna i funkcjonalna

| Krok | Narzędzie | Wersja | Język | Środowisko | Komenda (przykład) | Wejście | Wyjście | Uwagi |
|------|-----------|--------|-------|------------|-------------------|---------|---------|-------|
| 6.1 | Bakta | 1.11.4 | Python | serratia-ont | `bakta --db /path/to/db --threads 6 --output 07_bakta --prefix A9 A9.final.fasta` | A9.final.fasta | A9.{gff3,gbff,tsv,faa,ffn,fna,txt} | Baza danych v6.0 full; CDS, tRNA, rRNA, ncRNA, CRISPR, sORF, pseudogeny, oriC |
| 6.2 | tRNAscan-SE | 2.0.12 | C / Perl | via Bakta | wywoływane wewnętrznie | A9.fna | tRNA w A9.gff3 | Zależność Bakta |
| 6.3 | Aragorn | 1.2.41 | C | via Bakta | wywoływane wewnętrznie | A9.fna | rRNA w A9.gff3 | Zależność Bakta |
| 6.4 | CMscan (Infernal) | 1.1.5 | C | via Bakta | wywoływane wewnętrznie | A9.fna | ncRNA w A9.gff3 | Zależność Bakta |
| 6.5 | Pyrodigal | 3.7.0 | Python / C | via Bakta | wywoływane wewnętrznie | A9.fna | CDS w A9.gff3 | Zależność Bakta |
| 6.6 | Diamond | 2.1.23 | C++ | via Bakta | wywoływane wewnętrznie | A9.faa | adnotacje proteinowe w A9.tsv | BLASTP-like; szybkie wyszukiwanie w DB białek |
| 6.7 | BLASTN | 2.16.0 | C++ | via Bakta | wywoływane wewnętrznie | A9.fna | adnotacje nukleotydowe w A9.tsv | |
| 6.8 | Pyhmmer (HMMER) | 0.12.0 | Python / C | via Bakta | wywoływane wewnętrznie | A9.faa | adnotacje domenowe w A9.tsv | |

## 7. Identyfikacja taksonomiczna

| Krok | Narzędzie | Wersja | Język | Środowisko | Komenda (przykład) | Wejście | Wyjście | Uwagi |
|------|-----------|--------|-------|------------|-------------------|---------|---------|-------|
| 7.1 | barrnap | 0.8 | Perl | serratia-ont | `barrnap --kingdom bac --threads 4 A9.fna > A9.16S.gff` | A9.final.fasta | A9.16S.fasta | 17 hitów; 10 pełnej długości; 3 unikalne po deduplikacji seqkit rmdup |
| 7.2 | seqkit | 2.13.0 | Go | serratia-ont | `seqkit rmdup -s A9.16S.full.fasta > A9.16S.full.dedup.fasta` | A9.16S.full.fasta | A9.16S.full.dedup.fasta | 3 unikalne pełnodługościowe sekwencje 16S |
| 7.3 | fastANI | 1.34 | C++ | bio | `fastANI -q A9.final.fasta --rl ref_list.txt -o A9.fastani.tsv` | A9.final.fasta, ref_list.txt | A9.fastani.tsv | 5 genomów referencyjnych; najlepszy hit: *B. subtilis* str. 168 ANI=98.626% |

## 8. Klastry genów biosyntezy (BGC)

| Krok | Narzędzie | Wersja | Język | Środowisko | Komenda (przykład) | Wejście | Wyjście | Uwagi |
|------|-----------|--------|-------|------------|-------------------|---------|---------|-------|
| 8.1 | antiSMASH | 8.0.4 | Python | antismash | `antismash --taxon bacteria --genefinding-tool none A9.gbff --output-dir 10_antismash` | A9.gbff | A9.gbk, contig_1.region*.gbk | 12 regionów BGC: NRPS×4, sactipeptide, pulcherriminic acid, T3PKS, terpene, other×4 |
| 8.2 | Python (custom) | 3.11 | Python | .venv | `python scripts/a9_bgc_counts.py` | A9_regions_summary.txt | A9_BGC_summary.tsv, A9_bgc_class_counts.tsv | Skrypt własny |

## 9. Adnotacja funkcjonalna (COG, KEGG, GO)

| Krok | Narzędzie | Wersja | Język | Środowisko | Komenda (przykład) | Wejście | Wyjście | Uwagi |
|------|-----------|--------|-------|------------|-------------------|---------|---------|-------|
| 9.1 | eggNOG-mapper | 2.1.13 | Python | kegg_annot | `emapper.py -i A9.faa --itype proteins -o A9 --cpu 6` | A9.faa | A9.emapper.annotations | Baza eggNOG v5; COG, KEGG KO, GO, CAZy, PFAM |
| 9.2 | Python (custom) | 3.11 | Python | .venv | `python scripts/make_A9_kegg_top.py` | A9.emapper.annotations | A9_eggnog_KO.tsv, A9_kegg_top_pathways.tsv | Skrypt własny |

## 10. Geny oporności na antybiotyki (AMR)

| Krok | Narzędzie | Wersja | Język | Środowisko | Komenda (przykład) | Wejście | Wyjście | Uwagi |
|------|-----------|--------|-------|------------|-------------------|---------|---------|-------|
| 10.1 | AMRFinderPlus | 4.2.7 | C++ / Python | via Bakta | wywoływane wewnętrznie | A9.fna / A9.faa | AMR w 07_bakta/A9.tsv | |
| 10.2 | Python (custom) | 3.11 | Python | .venv | `python scripts/a9_amr_table.py && python scripts/a9_amr_summary.py` | A9.tsv, A9_amr_quick_hits.txt | A9_amr_curated_table.tsv, A9_amr_summary.tsv | 4 kategorie: specific_amr, efflux_background, environmental_resistance, uncertain |

## 11. Screening genów rolniczych / PGPB

| Krok | Narzędzie | Wersja | Język | Środowisko | Komenda (przykład) | Wejście | Wyjście | Uwagi |
|------|-----------|--------|-------|------------|-------------------|---------|---------|-------|
| 11.1 | Python (custom BLAST + keyword) | 3.11 | Python | .venv | `python 11_agri_screen/a9_agri_screen_v2.py` | A9.tsv, A9.faa | A9_agri_screen_hits_v2.tsv | BLAST + keyword matching; 57 priorytetowych genów |
| 11.2 | Python (custom) | 3.11 | Python | .venv | `python scripts/make_A9_functional_master.py` | A9.tsv, agri hits, eggnog | A9_functional_master_table.fixed.tsv | 4137 genów; kolumna priority_flag; 57 priorytetowych genów agri |

## 12. Screening plazmidów / markerów mobilności

| Krok | Narzędzie | Wersja | Język | Środowisko | Komenda (przykład) | Wejście | Wyjście | Uwagi |
|------|-----------|--------|-------|------------|-------------------|---------|---------|-------|
| 12.1 | BLASTN (custom script) | 2.16.0 | Python / bash | serratia-ont | `blastn -query A9.fna -db plasmid_db ...` | A9.final.fasta | A9_plasmid_marker_hits_precise.txt, A9_mobility_hits_precise.txt | Screening replikonów plazmidowych i genów mobilności |

## 13. Wizualizacja i figury

| Krok | Narzędzie | Wersja | Język | Środowisko | Komenda (przykład) | Wejście | Wyjście | Uwagi |
|------|-----------|--------|-------|------------|-------------------|---------|---------|-------|
| 13.1 | pyCirclize | 1.10.1 | Python | .venv | `python scripts/a9_linear_chromosome_map_v3.py` | A9.gff3, antiSMASH | Fig1_circular_chromosome_map.{png,svg} | Warstwy: CDS, tRNA, rRNA, BGC, GC skew |
| 13.2 | matplotlib / pyCirclize | 3.x / 1.10.1 | Python | .venv | `python scripts/a9_linear_chromosome_map_v3.py` | A9.gff3 | Fig2_linear_chromosome_map.png | |
| 13.3 | matplotlib, seaborn | 3.x | Python | .venv | `python scripts/a9_make_thematic_figures.py && python scripts/a9_make_venn_hotspot_radar.py` | master table, AMR, BGC | Fig3–Fig11 | COG, Agri, KEGG, AMR, Venn, hotspot, radar |
| 13.4 | pathview (R Bioconductor) | 1.50.0 | R | pathview_r | `Rscript scripts/Fig8_pathview_script.R` | A9_eggnog_KO.tsv | kegg_maps/ | R 4.5.2 + pathview 1.50.0 + ggplot2 4.0.2 |
| 13.5 | ggplot2 (R) | 3.5.2 / R 4.3.1 | R | r_env | `Rscript scripts/a9_plot_feature_counts.R` | A9_feature_type_counts.tsv | A9_feature_type_counts.png | |
| 13.6 | ggplot2 (R) | 3.5.2 / R 4.3.1 | R | r_env | `Rscript scripts/a9_flat_summary_figure.R` | A9_functional_master_table.fixed.tsv | A9_flat_summary_figure.png | |
