# Expe 1 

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
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/results_fp/times.png]]

#### fp rate
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/results_fp/fp_rates.png]]

#### times
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/results_fp/averages.png]]

# Expe 2

### Positive and negative queries

FPr(Q) = #FP - #Negatives  
(#Negatives = all_ids - Fulgor(Q))  

+ Positive (sampled from indexed files) and negative (randomly generated) sequences
+ thresholds (r) : 1, 0.9, 0.8  
+ 5000 seqs for each point

[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/results_fp/neg_pos_result.png]]

Additionnal data : standard deviation for positive queries
+ r=1 : [0.26, 0.27, 0.26, 0.25, 0.31, 0.24, 0.16, 0.14, 0.14, 0.12, 0.12, 0.10, 0.10, 0.09, 0.09, 0.08, 0.08, 0.08, 0.07, 0.07, 0.07, 0.07, 0.07, 0.08, 0.076]
+ r=0.9 : [0.27, 0.26, 0.27, 0.25, 0.27, 0.32, 0.25, 0.27, 0.29, 0.32, 0.28, 0.29, 0.32, 0.32, 0.33, 0.35, 0.33, 0.33, 0.33, 0.35, 0.36, 0.36, 0.36, 0.34, 0.32]
+ r=0.8 : [0.28, 0.26, 0.29, 0.28, 0.28, 0.31, 0.36, 0.34, 0.35, 0.37, 0.36, 0.39, 0.40, 0.41, 0.41, 0.42, 0.42, 0.42, 0.43, 0.43, 0.44, 0.44, 0.44, 0.44, 0.45]

### mixed queries

-> kaminari not being a superset of fulgor

[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/results_fp/mixed_queries.png]]

Additionnal data : (#times kaminari has bigger answer set, #times fulgor has bigger answer set)
+ r=1 : [(786, 207), (861, 352), (1281, 495), (483, 556), (691, 1146), (402, 1186), (335, 1301), (293, 1379), (168, 1523), (146, 1566), (141, 1559), (138, 1554), (145, 1549), (119, 1556), (112, 1549), (100, 1129), (93, 1138), (105, 1110), (97, 1103), (94, 1093), (93, 1092), (98, 1088), (93, 956), (92, 950), (28, 395)]
+ r=0.9 : [(936, 175), (814, 324), (843, 474), (648, 537), (789, 579), (777, 1171), (590, 1356), (932, 1368), (1288, 1514), (1387, 1516), (833, 1475), (825, 1562), (727, 1538), (860, 1526), (776, 1534), (804, 1552), (663, 1556), (661, 1561), (665, 1555), (709, 1560), (830, 1570), (846, 1570), (797, 1563), (766, 1552), (351, 870)]
+ r=0.8 : [(1176, 138), (1231, 287), (1079, 425), (1724, 490), (1607, 535), (1177, 1103), (1441, 1220), (1144, 1278), (1133, 1456), (1295, 1480), (1291, 1474), (1043, 1451), (1127, 1485), (1192, 1504), (1225, 1498), (1209, 1498), (1192, 1537), (1187, 1551), (1156, 1541), (1167, 1531), (1096, 1520), (1116, 1539), (972, 1555), (949, 1567), (695, 1727)]

