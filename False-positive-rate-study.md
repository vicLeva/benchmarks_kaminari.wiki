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

Additionnal data : (#times fulgor has bigger answer set, #times kaminari has bigger answer set)
+ r=1 : [([207], [786]), ([352], [861]), ([495], [1281]), ([556], [483]), ([1146], [691]), ([1186], [402]), ([1301], [335]), ([1379], [293]), ([1523], [168]), ([1566], [146]), ([1559], [141]), ([1554], [138]), ([1549], [145]), ([1556], [119]), ([1549], [112]), ([1129], [100]), ([1138], [93]), ([1110], [105]), ([1103], [97]), ([1093], [94]), ([1092], [93]), ([1088], [98]), ([956], [93]), ([950], [92]), ([395], [28])]
+ r=0.9 : [([175], [936]), ([324], [814]), ([474], [843]), ([537], [648]), ([579], [789]), ([1171], [777]), ([1356], [590]), ([1368], [932]), ([1514], [1288]), ([1516], [1387]), ([1475], [833]), ([1562], [825]), ([1538], [727]), ([1526], [860]), ([1534], [776]), ([1552], [804]), ([1556], [663]), ([1561], [661]), ([1555], [665]), ([1560], [709]), ([1570], [830]), ([1570], [846]), ([1563], [797]), ([1552], [766]), ([870], [351])]
+ r=0.8 : [([138], [1176]), ([287], [1231]), ([425], [1079]), ([490], [1724]), ([535], [1607]), ([1103], [1177]), ([1220], [1441]), ([1278], [1144]), ([1456], [1133]), ([1480], [1295]), ([1474], [1291]), ([1451], [1043]), ([1485], [1127]), ([1504], [1192]), ([1498], [1225]), ([1498], [1209]), ([1537], [1192]), ([1551], [1187]), ([1541], [1156]), ([1531], [1167]), ([1520], [1096]), ([1539], [1116]), ([1555], [972]), ([1567], [949]), ([1727], [695])]

