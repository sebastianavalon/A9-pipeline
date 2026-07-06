# TableS3 — Workflow asemblacji genomu A9

## 1. Sekwencjonowanie (Oxford Nanopore)

| Parametr | Wartość | Jednostka | Źródło | Uwagi |
|----------|---------|-----------|--------|-------|
| Platforma | Oxford Nanopore Technologies (ONT) | | | MinION / PromethION; long-read sequencing |
| Oprogramowanie basecalling | Dorado | | 04_dorado_align/ | High-accuracy model; scalone BAM z wielu plików |
| Format odczytów | POD5 → FASTQ | | pod5/ → fastq/ | Surowy sygnał POD5 konwertowany do FASTQ przez Dorado |
| Filtracja jakościowa | Filtlong | | 02_filtlong/ | Progi minimalnej długości i jakości; usunięto krótkie/niskojakościowe odczyty |
| Odczyty zmapowane do finalnej asemblacji | **93.15%** | % primary mapped | A9_racon1_alignment.flagstat.txt | samtools flagstat; 115 869 / 124 390 odczytów primary mapped |
| Łączna liczba odczytów (primary) | **124 390** | odczyty | A9_racon1_alignment.flagstat.txt | QC-passed primary reads |

## 2. Asemblacja de novo (Flye)

| Parametr | Wartość | Jednostka | Źródło | Uwagi |
|----------|---------|-----------|--------|-------|
| Asembler | Flye | | 03_flye/ | De novo long-read assembler zoptymalizowany dla danych ONT |
| Liczba contigów | **1** | contig | assembly_info.txt | Pojedynczy kolisty contig — kompletna asemblacja chromosomu |
| Długość asemblacji (surowa) | **4 044 688** | bp | assembly_info.txt | Przed polishingiem |
| Średnia głębokość sekwencjonowania | **216×** | × | assembly_info.txt | Pokrycie oszacowane przez Flye |
| Kolisty chromosom | **TAK** | | assembly_info.txt | circ. = Y w assembly_info.txt |
| Status powtórzeń | Brak nierozwiązanych powtórzeń | | assembly_info.txt | repeat = N; mult. = 1 |

## 3. Polishing

### 3a. Racon (runda 1)

| Parametr | Wartość | Jednostka | Źródło | Uwagi |
|----------|---------|-----------|--------|-------|
| Narzędzie | Racon | | A9.racon1.fasta | Consensus polishing z odczytami ONT; 1 runda |
| Długość asemblacji po Racon | **4 044 581** | bp | A9.racon1.fasta | seqkit stats |

### 3b. Dorado polish

| Parametr | Wartość | Jednostka | Źródło | Uwagi |
|----------|---------|-----------|--------|-------|
| Narzędzie | Dorado (tryb polish) | | A9.dorado1.fasta | Polishing oparty na sieciach neuronowych |
| Długość asemblacji po Dorado | **4 044 680** | bp | A9.dorado1.fasta | Finalna długość asemblacji używana we wszystkich analizach downstream |

## 4. Kontrola jakości — QUAST

| Parametr | Wartość | Jednostka | Źródło |
|----------|---------|-----------|--------|
| Liczba contigów | **1** | contig | quast_A9/report.txt |
| Całkowita długość | **4 044 680** | bp | quast_A9/report.txt |
| Największy contig | **4 044 680** | bp | quast_A9/report.txt |
| Zawartość GC | **43.91** | % | quast_A9/report.txt |
| N50 | **4 044 680** | bp | quast_A9/report.txt |
| N90 | **4 044 680** | bp | quast_A9/report.txt |
| L50 | **1** | contig | quast_A9/report.txt |
| L90 | **1** | contig | quast_A9/report.txt |
| N per 100 kbp | **0.00** | N/100 kbp | quast_A9/report.txt |

> Brak niezidentyfikowanych zasad (N = 0); kompletna, wysokiej jakości asemblacja.

## 4b. Kontrola jakości — samtools flagstat

| Parametr | Wartość | Jednostka | Źródło |
|----------|---------|-----------|--------|
| Łączne odczyty | **148 627** | odczyty | A9_racon1_alignment.flagstat.txt |
| Odczyty primary | **124 390** | odczyty | A9_racon1_alignment.flagstat.txt |
| Zmapowane (wszystkie) | **140 106 (94.27%)** | | A9_racon1_alignment.flagstat.txt |
| Zmapowane (primary) | **115 869 (93.15%)** | | A9_racon1_alignment.flagstat.txt |

## 5. Adnotacja strukturalna (Bakta)

| Parametr | Wartość | Jednostka | Źródło |
|----------|---------|-----------|--------|
| Narzędzie | Bakta v1.11.4 | | 07_bakta/A9.txt |
| Wersja bazy danych | v6.0, full | | DOI: 10.1099/mgen.0.000685 |
| CDS | **3 986** | geny | 07_bakta/A9.txt |
| Gęstość kodowania | **89.7** | % | 07_bakta/A9.txt |
| Geny tRNA | **86** | geny | 07_bakta/A9.txt |
| Geny rRNA | **30** | geny | (16S, 23S, 5S) |
| ncRNA | **25** | geny | 07_bakta/A9.txt |
| Regiony ncRNA | **67** | | 07_bakta/A9.txt |
| Pseudogeny | **19** | | 07_bakta/A9.txt |
| Białka hipotetyczne | **90** | | ~2.3% CDS |
| sORFs | **8** | | małe otwarte ramki odczytu |
