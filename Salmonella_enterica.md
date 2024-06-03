## Salmonella Enterica - Pangenome

+ 4546 .fasta files
+ 21GB uncompressed .fasta files (total)
+ according to cobs `doc-list` tool :
  - minimum 31-mers: 4,329,157
  - maximum 31-mers: 5,577,093
  - average 31-mers: 4,862,991
  - total 31-mers: 22,107,159,189 
+ for RAMBO
  - need of counted kmers as input
  - use of KMC
  - kmer counted files : 700GB


## Building indexes

|          Tool |              Time Build | Peak mem  usage (GB) | Index size (disk)(GB) |
|--------------:|------------------------:|---------------------:|----------------------:|
|          COBS |                  22m52s |                 7.72 |                   7.4 |
|           PAC |                  31m17s |                 1.03 |                  16.0 |
|       kmindex |                  67m50s |   5.11 (not updated) |                    37 |
|        Raptor |                  30m41s |                29.48 |                  28.0 |
|         RAMBO |                    ~32h |                   NA |                    NA |
|   fulgor (PC) |                  15m17s |                 6.56 |                 0.253 |
| kaminari (PC) |                  29m53s |                13.08 |                 0.134 |

## Kaminari / fulgor space breakdown

#### Kaminari

```
Step 1: reading files
        total k-mers: 22,105,111,708
        total m-mers: 22,109,928,350
        total minimizers (with repetitions): 3,159,959,974
Step 2: aggregating colors
Step 3: building the MPHF for 5,321,066 minimizers (8,261,979 w/o canonical)
Step 4: list deduplication and mapping
```

+ m_num_total_integers 1,238,252,423 || (1,199,741,856 w/o canonical)
+ total bits for ints = 924,018,955 (=115MB) || 2,994,706,286 (=347MB)
+ total bits per offsets = 8170304 (=1.02MB) || 15528576 (=1.94MB)
+ total bits = 932189259 (=116MB) || 3010234862 (=376MB)        
+ offsets: 0.00659825 bits/int || 0.0129433 bits/int
+ lists: 0.746228 bits/int || 2.49613 bits/int
+ Number of colors (lists of ids): 615,403 || 1,094,308
+ The list of input filenames weights: **530676 Bytes (=0.53MB) (1%)** || 439756 Bytes (=0.43MB) (0.1%)
+ The MPHF of minimizers weights: **1563876 Bytes (=1.56MB) (1%)** || 2366936 Bytes (=2.36MB) (0.5%)
+ Colors weight: **116523692 Bytes (116.52MB) (83%)** || 376279388 Bytes (=376.27MB) (91.3%)
+ The mapping from minimizers to colors weights: **21284272 Bytes (21.28MB) (15%)** || 33047924 Bytes (=33.04MB) (8.1%)
--> with compact vector : 15MB instead of 21MB for mapping (full index is 133MB instead of 140MB)

+ Written 139902535 (=139.90) || 412134023 Bytes (=412.13MB)


#### Fulgor

+ num_unitigs 1,884,865
+ num_distinct_colors 972,178

+ m_num_total_integers 2,139,057,102
+ total bits for ints = 1586995456 (=198MB)
+ total bits per offsets = 12791696 (=1.6MB)
+ total bits = 1599787152 (=200MB)
+ offsets: 0.00598006 bits/int
+ lists: 0.741914 bits/int

```
SPACE BREAKDOWN:
  minimizers: 0.431941 [bits/kmer]
  pieces: 0.394388 [bits/kmer]
  num_super_kmers_before_bucket: 0.302511 [bits/kmer]
  offsets: 5.8751 [bits/kmer]
  strings: 4.58267 [bits/kmer]
  skew_index: 0.0289185 [bits/kmer]
  weights: 3.36159e-05 [bits/kmer]
    weight_interval_values: 5.84625e-06 [bits/kmer]
    weight_interval_lengths: 2.19234e-05 [bits/kmer]
    weight_dictionary: 5.84625e-06 [bits/kmer]
```
```
SPACE BREAKDOWN:
  K2U: 63578912 bytes / 0.0635789 GB (24.0502%)
  CCs: 199973414 bytes / 0.199973 GB (75.6445%)
  Other: 807072 bytes / 0.000807072 GB (0.305293%)
    U2C: 294568 bytes / 0.000294568 GB (0.111427%)
    filenames: 512504 bytes / 0.000512504 GB (0.193866%)
Color id range 0..4545
Number of distinct color classes: 972178
Number of ints in distinct color classes: 2139057102 (0.747894 bits/int)
k: 31
m: 19 (minimizer length used in K2U)
Number of kmers in dBG: 43788757 (11.6156 bits/kmer)
Number of unitigs in dBG: 1884865
```

+ colors: 0.741914 bits/int
+ offsets: 0.00598011 bits/int



## kaminari multiple k & m

|  k |  m | size(MB) | nb_minimisers | nb_colors |
|---:|---:|---------:|--------------:|----------:|
| 21 |  6 |    0.400 |         1,143 |       220 |
|    | 10 |       16 |       218,545 |    89,459 |
|    | 14 |      183 |     6,327,697 | 1,086,649 |
|    |    |          |               |           |
| 27 | 12 |       99 |     1,397,646 |   680,131 |
|    | 16 |      134 |     5,312,631 |   649,493 |
|    | 20 |      165 |     8,334,563 |   714,666 |
|    |    |          |               |           |
| 31 | 16 |      117 |     4,103,820 |   579,694 |
|    | 20 |      141 |     5,827,915 |   637,394 |
|    | 24 |      175 |     8,926,807 |   732,572 |
|    |    |          |               |           |
| 35 | 20 |      124 |     4,496,589 |   577,890 |
|    | 24 |      149 |     6,234,869 |   656,744 |
|    | 28 |      184 |     9,489,819 |   749,443 |
|    |    |          |               |           |
| 41 | 26 |      135 |     4,957,455 |   606,233 |
|    | 30 |      161 |     6,815,255 |   681,255 |
|    | 34 |    0.368 |             8 |         1 |