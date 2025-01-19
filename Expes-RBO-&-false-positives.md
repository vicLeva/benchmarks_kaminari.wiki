# False positives when lists are <25 docs long AND when dealing with negative queries

|            |      | POS : sample size | POS : FPR |   | NEG : distrib [#0, #1, #2, #3, #4+] |
|------------|------|-------------------|-----------|---|-------------------------------------|
| ecoli      | 80   | 3245              | 0.040     |   | [49981, 8, 4, 2, 5]                 |
|            | 500  | 2615              | 0.010     |   | [50000, 0, 0, 0, 0]                 |
|            | 2000 | 3808              | 0.008     |   | [50000, 0, 0, 0, 0]                 |
| human      | 80   | 2107              | 0.187     |   | [20151, 786, 283, 157, 28623]       |
|            | 500  | 456               | 0.099     |   | [49785, 1, 0, 0, 214]               |
|            | 2000 | 168               | 0.128     |   | [50000, 0, 0, 0, 0]                 |
| gut        | 80   | 48133             | 0.042     |   | [50000, 0, 0, 0, 0]                 |
|            | 500  | 49340             | 0.001     |   | [50000, 0, 0, 0, 0]                 |
|            | 2000 | 49722             | 0.0002    |   | [50000, 0, 0, 0, 0]                 |
| salmonella | 80   | 270               | 0.025     |   | [50000, 0, 0, 0, 0]                 |
|            | 500  | 244               | 0.003     |   | [50000, 0, 0, 0, 0]                 |
|            | 2000 | 175               | 0.00      |   | [50000, 0, 0, 0, 0]                 |


# False positives through RBO (main result)

# p = 0.2 (GUT only)
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_p0.2_gut_500_pos.png]]

# p = 0.3 (GUT only)
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_p0.3_gut_500_pos.png]]

# p = 0.4 (GUT only)
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_p0.4_gut_500_pos.png]]

## p = 0.8
### ecoli
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_p0.8_ecoli_500_pos.png]]
### gut
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_p0.8_gut_500_pos.png]]

# p = 0.85
### ecoli
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_p0.85_ecoli_500_pos.png]]
### ecoli
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_p0.85_gut_500_pos.png]]


# p = 0.875
### ecoli
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_p0.875_ecoli_500_pos.png]]
### ecoli
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_p0.875_gut_500_pos.png]]


# p = 0.9
### ecoli
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_p0.9_ecoli_500_pos.png]]
### ecoli
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_p0.9_gut_500_pos.png]]


# p = 0.925
### ecoli
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_p0.925_ecoli_500_pos.png]]
### ecoli
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_p0.925_gut_500_pos.png]]
