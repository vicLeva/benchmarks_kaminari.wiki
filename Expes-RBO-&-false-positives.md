# False positives when lists are <10 docs long AND when dealing with negative queries

|            | b0 : distrib [#0, #1, #2, #3, #4+] |   | b1 : distrib [#0, #1, #2, #3, #4+] |
|------------|------------------------------------|---|------------------------------------|
| ecoli      | [50000, 0, 0, 0, 0]                |   | [50000, 0, 0, 0, 0]                |
| human      | [12, 11, 12, 16, 49949]            |   | [50000, 0, 0, 0, 0]                |
| gut        | [50000, 0, 0, 0, 0]                |   | [50000, 0, 0, 0, 0]                |
| salmonella | [50000, 0, 0, 0, 0]                |   | [50000, 0, 0, 0, 0]                |

# Short list (<10 elements), positive queries, fpr is |set_kam - set_fur| / |set_kam|
```
Computing FPRs for ecoli (pos queries of length 1000)
        Size of sample : 1598  Average FPR: 0.36191114478175934
Computing FPRs for human (pos queries of length 1000)
        Size of sample : 73  Average FPR: 0.7983168352802669
Computing FPRs for gut (pos queries of length 1000)
        Size of sample : 48888  Average FPR: 0.0550825956912649
Computing FPRs for salmonella (pos queries of length 1000)
        Size of sample : 247  Average FPR: 0.12752189258818883
```
