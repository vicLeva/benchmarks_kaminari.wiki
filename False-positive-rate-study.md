# Expe 1 

FPr = nb_answers with at least 1FP / nb_answers 

+ done on [Salmonella Enterica - Pangenome](https://github.com/vicLeva/benchmarks_kaminari/wiki/Salmonella_enterica).
+ query **n** seqs of size 50, 60, 70, 80, 90, 100, 150, 200, 250, ..., 950, 1000 nucleotides.
+ tried with 
  - r=1.0 (**n** = 50000)
  - r=0.8 (**n** = 25000)
  - r=0.6 (**n** = 5000)
  - r=0.4 (**n** = 1000)
  - r=0.2 (**n** = 100)

## Results : 

#### times
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_fp_study/times.png]]

#### fp rate
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_fp_study/fp_rates.png]]

#### times
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_fp_study/averages.png]]

# Expe 2

### Positive and negative queries

FPr(Q) = #FP / #Negatives  
(#Negatives = all_ids - Fulgor(Q))  

+ Positive (sampled from indexed files) and negative (randomly generated) sequences
+ thresholds (r) : 1, 0.9, 0.8  
+ 5000 seqs for each point

[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_fp_study/neg_pos_result.png]]

Additionnal data : standard deviation for positive queries
+ r=1 : [0.26, 0.27, 0.26, 0.25, 0.31, 0.24, 0.16, 0.14, 0.14, 0.12, 0.12, 0.10, 0.10, 0.09, 0.09, 0.08, 0.08, 0.08, 0.07, 0.07, 0.07, 0.07, 0.07, 0.08, 0.076]
+ r=0.9 : [0.27, 0.26, 0.27, 0.25, 0.27, 0.32, 0.25, 0.27, 0.29, 0.32, 0.28, 0.29, 0.32, 0.32, 0.33, 0.35, 0.33, 0.33, 0.33, 0.35, 0.36, 0.36, 0.36, 0.34, 0.32]
+ r=0.8 : [0.28, 0.26, 0.29, 0.28, 0.28, 0.31, 0.36, 0.34, 0.35, 0.37, 0.36, 0.39, 0.40, 0.41, 0.41, 0.42, 0.42, 0.42, 0.43, 0.43, 0.44, 0.44, 0.44, 0.44, 0.45]

### mixed queries

-> kaminari not being a superset of fulgor

[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_fp_study/mixed_queries.png]]

Additionnal data : 

[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_fp_study/r1_mixed_whoisbigger.png]]
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_fp_study/r09_mixed_whoisbigger.png]]
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_fp_study/r08_mixed_whoisbigger.png]]

# Expe 3

FPr(Q) = |kaminari(Q)_recall(m) - fulgor(Q)| / |kaminari(Q)_recall(m)|  
kaminari(Q)_recall(m) = the first m% docids of the query Q in kaminari's index (docids are sorted by #of kmers)

Results for different values of m :

[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_fp_study/pos_mixed_04.png]]
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_fp_study/pos_mixed_06.png]]
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_fp_study/pos_mixed_08.png]]
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_fp_study/pos_mixed_1.png]]

