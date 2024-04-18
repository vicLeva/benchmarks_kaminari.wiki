# Metagenomics data from gut (Holopig project)

## Datasets 

``` bash
#total : 17GB
wget https://ng6.toulouse.inra.fr/fileadmin/data_seqoccin/analyze/9326a12c9/m64244_220604_014233.hifi_reads.fastq.gz #8.5GB
wget https://ng6.toulouse.inra.fr/fileadmin/data_seqoccin/analyze/6f8390c94/m64122_220314_100914.hifi_reads.fastq.gz #8.5GB
```
Then split into 32 different files for an experiment

## Kaminari 

**index size : 1400MB**

``` bash
Step 1: reading files
	total k-mers: 25803148377
	total m-mers: 25869675801
	total minimizers (with repetitions): 3692398706
Step 2: aggregating colors
Step 3: building the MPHF for 325899586 minimizers
Step 4: list deduplication and mapping
m_num_docs: 32
m_sparse_set_threshold_size 8
m_very_dense_set_threshold_size 24
	m_num_total_integers 63891856
	total bits for ints = 196417456
	total bits per offsets = 41130624
	total bits = 237548080n	offsets: 0.643754 bits/int
	lists: 3.07422 bits/int
Number of ids: 32
Number of colors (lists of ids):5073726
The list of input filenames weights: 3199 Bytes
The MPHF of minimizers weights: 90941212 Bytes
Colors weight: 29693540 Bytes
The mapping from minimizers to colors weights: 1303598352 Bytes

Written 1424236322 Bytes
	Command being timed: "./kaminari/build/kaminari build -i ../data/gut_genomes.list -o ../indexes/gut_index.kaminari -k 31 -m 19 -t 4 -a -d kaminari/build/tmp -g 8 -v 1"
	User time (seconds): 29003.85
	System time (seconds): 758.39
	Percent of CPU this job got: 279%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 2:57:20
	Maximum resident set size (kbytes): 12935236
```


## Fulgor

**index size : 4000MB

``` bash
build -l ../data/gut_genomes.list -o ../indexes/gut_index -k 31 -m 19 -d ./fulgor/working -g 8 -t 4 --verbose 

num_kmers 2740894444
num_super_kmers 579957375

SPACE BREAKDOWN:
  minimizers: 0.394656 [bits/kmer]
  pieces: 0.33652 [bits/kmer]
  num_super_kmers_before_bucket: 0.294762 [bits/kmer]
  offsets: 6.98261 [bits/kmer]
  strings: 4.15033 [bits/kmer]
  skew_index: 0.108837 [bits/kmer]
  weights: 5.37051e-07 [bits/kmer]
    weight_interval_values: 9.34002e-08 [bits/kmer]
    weight_interval_lengths: 3.50251e-07 [bits/kmer]
    weight_dictionary: 9.34002e-08 [bits/kmer]
  --------------
  total: 12.2677 [bits/kmer]

SPACE BREAKDOWN:
  K2U: 4203064812 bytes / 4.20306 GB (99.0135%)
  CCs: 26526530 bytes / 0.0265265 GB (0.624897%)
  Other: 15351659 bytes / 0.0153517 GB (0.361646%)
    U2C: 15348576 bytes / 0.0153486 GB (0.361573%)
    filenames: 3083 bytes / 3.083e-06 GB (7.26276e-05%)
Color id range 0..31
Number of distinct color classes: 4566239
Number of ints in distinct color classes: 57263325 (3.7059 bits/int)
k: 31
m: 19 (minimizer length used in K2U)
Number of kmers in dBG: 2740894444 (12.2677 bits/kmer)
Number of unitigs in dBG: 98230579

CCs SPACE BREAKDOWN:
num. lists of size > 0 and <= 3: 5488 (0.120186%) -- integers: 15904 (0.0277734%) -- bits/int: 7.72523 -- 0.0578958% of total space
num. lists of size > 3 and <= 6: 558307 (12.2268%) -- integers: 3097486 (5.4092%) -- bits/int: 5.57924 -- 8.14355% of total space
num. lists of size > 6 and <= 9: 1122651 (24.5859%) -- integers: 8952903 (15.6346%) -- bits/int: 4.89033 -- 20.6316% of total space
num. lists of size > 9 and <= 12: 925937 (20.2779%) -- integers: 10137493 (17.7033%) -- bits/int: 3.65351 -- 17.453% of total space
num. lists of size > 12 and <= 15: 694491 (15.2093%) -- integers: 9668911 (16.885%) -- bits/int: 2.89433 -- 13.1873% of total space
num. lists of size > 15 and <= 18: 493517 (10.808%) -- integers: 8351035 (14.5836%) -- bits/int: 2.42296 -- 9.53489% of total space
num. lists of size > 18 and <= 21: 345922 (7.57564%) -- integers: 6892465 (12.0364%) -- bits/int: 2.05773 -- 6.68331% of total space
num. lists of size > 21 and <= 24: 256825 (5.62443%) -- integers: 5886739 (10.2801%) -- bits/int: 1.7667 -- 4.90079% of total space
num. lists of size > 24 and <= 27: 140809 (3.0837%) -- integers: 3630381 (6.3398%) -- bits/int: 1.38809 -- 2.37465% of total space
num. lists of size > 29 and <= 32: 22292 (0.488192%) -- integers: 630008 (1.10019%) -- bits/int: 1.04189 -- 0.309312% of total space

	Command being timed: "./fulgor/build/fulgor build -l ../data/gut_genomes.list -o ../indexes/gut_index -k 31 -m 19 -d ./fulgor/working -g 8 -t 4 --verbose"
	User time (seconds): 9102.72
	System time (seconds): 255.63
	Percent of CPU this job got: 301%
	Elapsed (wall clock) time (h:mm:ss or m:ss): 51:42.03
	Maximum resident set size (kbytes): 12716376
```
