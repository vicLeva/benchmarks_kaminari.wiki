# False positive when dealing with negative queries

|            | b0 : distrib [#0, #1, #2, #3, #4+] |   | b1 : distrib [#0, #1, #2, #3, #4+] |
|------------|------------------------------------|---|------------------------------------|
| ecoli      | [50000, 0, 0, 0, 0]                |   | [50000, 0, 0, 0, 0]                |
| human      | [12, 11, 12, 16, 49949]            |   | [50000, 0, 0, 0, 0]                |
| gut        | [50000, 0, 0, 0, 0]                |   | [50000, 0, 0, 0, 0]                |
| salmonella | [50000, 0, 0, 0, 0]                |   | [50000, 0, 0, 0, 0]                |

# Short list (<10 elements), positive queries, fpr is |set_kam - set_fur| / |set_kam|
|                            | ecoli  | gut    | human  | salmonella |
|----------------------------|--------|--------|--------|------------|
| FPR                        | 0.3619 | 0.0550 | 0.7983 | 0.1275     |
| Sample size                | 1598   | 48888  | 73     | 247        |
| #FP amongst best score set | 0      | 0      | 0      | 0          |
