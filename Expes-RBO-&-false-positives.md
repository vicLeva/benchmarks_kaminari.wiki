# False positives when lists are <10 docs long AND when dealing with negative queries

|            |      | POS : sample size | POS : FPR |   | NEG : distrib [#0, #1, #2, #3, #4+] |
|------------|------|-------------------|-----------|---|-------------------------------------|
| ecoli      | 80   | 1970              | 0.031     |   | [49981, 8, 4, 2, 5]                 |
|            | 500  | 1479              | 0.005     |   | [50000, 0, 0, 0, 0]                 |
|            | 2000 | 2312              | 0.005     |   | [50000, 0, 0, 0, 0]                 |
| human      | 80   | 1000              | 0.215     |   | [1060, 3791, 1549, 954, 42646]      |  
|            | 500  | 144               | 0.096     |   | [134, 85, 92, 83, 49606]            |
|            | 2000 | 41                | 0.112     |   | [0, 0, 0, 0, 50000]                 |
| gut        | 80   | 45325             | 0.035     |   | [50000, 0, 0, 0, 0]                 |
|            | 500  | 48440             | 0.001     |   | [50000, 0, 0, 0, 0]                 |
|            | 2000 | 49235             | 0.0002    |   | [50000, 0, 0, 0, 0]                 |
| salmonella | 80   | 236               | 0.021     |   | [50000, 0, 0, 0, 0]                 |
|            | 500  | 206               | 0.004     |   | [50000, 0, 0, 0, 0]                 |
|            | 2000 | 149               | 0.000     |   | [50000, 0, 0, 0, 0]                 |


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
