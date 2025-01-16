# False positives when lists are <25 docs long AND when dealing with negative queries

|            |      | POS : sample size | POS : FPR |   | NEG : distrib [#0, #1, #2, #3, #4+] |
|------------|------|-------------------|-----------|---|-------------------------------------|
| ecoli      | 80   | 3245              | 0.040     |   | [49981, 8, 4, 2, 5]                 |
|            | 500  | 2615              | 0.010     |   | [50000, 0, 0, 0, 0]                 |
|            | 2000 | 3808              | 0.008     |   | [50000, 0, 0, 0, 0]                 |
| human      | 80   | 2107              | 0.187     |   | [1060, 3791, 1549, 954, 42646]      |
|            | 500  | 456               | 0.099     |   | [134, 85, 92, 83, 49606]            |
|            | 2000 | 168               | 0.128     |   | [0, 0, 0, 0, 50000]                 |
| gut        | 80   | 48133             | 0.042     |   | [50000, 0, 0, 0, 0]                 |
|            | 500  | 49340             | 0.001     |   | [50000, 0, 0, 0, 0]                 |
|            | 2000 | 49722             | 0.0002    |   | [50000, 0, 0, 0, 0]                 |
| salmonella | 80   | 270               | 0.025     |   | [50000, 0, 0, 0, 0]                 |
|            | 500  | 244               | 0.003     |   | [50000, 0, 0, 0, 0]                 |
|            | 2000 | 175               | 0.00      |   | [50000, 0, 0, 0, 0]                 |


# False positives through RBO (main result)

p = 0.8

## ECOLI
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_ecoli_80_pos.png]]
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_ecoli_500_pos.png]]
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_ecoli_2000_pos.png]]

# HUMAN
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_human_80_pos.png]]
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_human_500_pos.png]]
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_human_2000_pos.png]]

# GUT
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_gut_80_pos.png]]
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_gut_500_pos.png]]
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_gut_2000_pos.png]]

# SALMONELLA
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_salmonella_80_pos.png]]
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_salmonella_500_pos.png]]
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_expe/figRBO_salmonella_2000_pos.png]]