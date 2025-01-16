# Testing RBO
### generate 2 shorts identical lists ...
`short_A=[6, 1, 2, 10, 7, 3, 5, 8, 9, 4]`
`short_B=[6, 1, 2, 10, 7, 3, 5, 8, 9, 4]`

[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_tests/short_B.png]]

### adding elements to second list ...
`short_C=[6, 1, 2, 10, 7, 3, 5, 8, 9, 4, 11, 13, 100]`
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_tests/short_C.png]]


### shuffling second list 10.000 times ...
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_tests/short_D.png]]

### adding new element to second list as rank 1 ...
`short_E=[100, 6, 1, 2, 10, 7, 3, 5, 8, 9, 4]`
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_tests/short_E.png]]

### moving last element in second list to rank 1 ...
`short_F=[4, 6, 1, 2, 10, 7, 3, 5, 8, 9]`
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_tests/short_F.png]]

### adding 3 new element to second list as best ranks ...
`short_G=[100, 101, 102, 6, 1, 2, 10, 7, 3, 5, 8, 9, 4]`
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_tests/short_G.png]]

### generate 2 long (500 elements) identical lists ...
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_tests/long_B.png]]

### adding elements to second list ...
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_tests/long_C.png]]

### shuffling second list 1.000 times ...
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_tests/long_D.png]]

### adding new element to second list as rank 1 ...
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_tests/long_E.png]]

### moving last element in second list to rank 1 ...
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_tests/long_F.png]]

### adding 3 new element to second list as best ranks ...
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_tests/long_G.png]]

### Polluting last 10% with 50 new elements ...
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_tests/long_H.png]]

### Polluting last 25% with 125 new elements ...
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_tests/long_I.png]]

### Polluting last 10% with 250 new elements ...
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_tests/long_J.png]]

### Testing Wrbo ...
[[https://github.com/vicLeva/benchmarks_kaminari/blob/main/figs_RBO_tests/Wrbos.png]]

+ Wrbo(d, p) : importance given to first *d* elements according to parameter *p*