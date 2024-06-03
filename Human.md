# Human genomic data

## Datasets : 
``` bash
#https://www.internationalgenome.org/data-portal/sample
#total : 12.5GB 

wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR016/ERR016162/ERR016162_2.fastq.gz #2.2GB
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR013/ERR013101/ERR013101_1.fastq.gz #0.9GB
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR018/ERR018547/ERR018547_2.fastq.gz #2.1GB
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR016/ERR016118/ERR016118_1.fastq.gz #1.9GB
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR016/ERR016119/ERR016119_1.fastq.gz #1.5GB
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR013/ERR013172/ERR013172_2.fastq.gz #1.9GB
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR013/ERR013172/ERR013172_1.fastq.gz #2.0GB
```


## Kaminari 

**index size : 837MB**

``` bash
/usr/bin/time -v ./kaminari/build/kaminari build -i ../data/human_genomes.list -o kaminari/build/tmp/human_index.kaminari -k 31 -m 19 -t 4 -a -d kaminari/build/tmp -g 8 -v 1
Step 1: reading files
	total k-mers: 2256277273
	total m-mers: 2698179478
	total minimizers (with repetitions): 354653213
Step 2: aggregating colors
Step 3: building the MPHF for 204638277 minimizers
Step 4: list deduplication and mapping
m_num_docs: 9
m_sparse_set_threshold_size 2
m_very_dense_set_threshold_size 6
processed 348 lists
	m_num_total_integers 1534
	total bits for ints = 4862
	total bits per offsets = 3200
	total bits = 8062n	offsets: 2.08605 bits/int
	lists: 3.16949 bits/int
Number of ids: 9
Number of colors (lists of ids):348
The list of input filenames weights: 953 Bytes
The MPHF of minimizers weights: 58289522 Bytes
Colors weight: 1036 Bytes
The mapping from minimizers to colors weights: 818553116 Bytes
--> with compact vector : 716MB instead of 818MB for mapping (full index weighs 774MB instead of 876MB)

Written 876844646 Bytes
	Command being timed: "./kaminari/build/kaminari build -i ../data/human_genomes.list -o kaminari/build/tmp/human_index.kaminari -k 31 -m 19 -t 4 -a -d kaminari/build/tmp -g 8 -v 1"
	User time (seconds): 11230.81
	System time (seconds): 31.75
	Percent of CPU this job got: 353%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 53:04.92
	Maximum resident set size (kbytes): 14028992
```


## Fulgor

**index size : 2200MB**

``` bash
build -l ../data/human_genomes.list -o ../indexes/human_index -k 31 -m 19 -d ./fulgor/working -g 8 -t 4 --verbose 

num_kmers 1541018925
num_super_kmers 318750933

SPACE BREAKDOWN:
  minimizers: 0.440605 [bits/kmer]
  pieces: 0.298233 [bits/kmer]
  num_super_kmers_before_bucket: 0.297711 [bits/kmer]
  offsets: 6.61902 [bits/kmer]
  strings: 3.86416 [bits/kmer]
  skew_index: 0.387715 [bits/kmer]
  weights: 9.55212e-07 [bits/kmer]
    weight_interval_values: 1.66124e-07 [bits/kmer]
    weight_interval_lengths: 6.22964e-07 [bits/kmer]
    weight_dictionary: 1.66124e-07 [bits/kmer]
  --------------
  total: 11.9074 [bits/kmer]

SPACE BREAKDOWN:
  K2U: 2293699310 bytes / 2.2937 GB (99.6748%)
  CCs: 1042 bytes / 1.042e-06 GB (4.52811e-05%)
  Other: 7481985 bytes / 0.00748199 GB (0.325137%)
    U2C: 7481056 bytes / 0.00748106 GB (0.325096%)
    filenames: 929 bytes / 9.29e-07 GB (4.03706e-05%)
Color id range 0..8
Number of distinct color classes: 348
Number of ints in distinct color classes: 1531 (5.44481 bits/int)
k: 31
m: 19 (minimizer length used in K2U)
Number of kmers in dBG: 1541018925 (11.9074 bits/kmer)
Number of unitigs in dBG: 47878445
CCs SPACE BREAKDOWN:
num. lists of size > 9 and <= 9: 348 (100%) -- integers: 1531 (100%) -- bits/int: 3.16068 -- 58.0494% of total space
  colors: 3.16068 bits/int
  offsets: 2.226 bits/int

	Command being timed: "./fulgor/build/fulgor build -l ../data/human_genomes.list -o ../indexes/human_index -k 31 -m 19 -d ./fulgor/working -g 8 -t 4 --verbose"
	User time (seconds): 2785.91
	System time (seconds): 53.44
	Percent of CPU this job got: 281%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 16:47.75
	Maximum resident set size (kbytes): 12035380
```