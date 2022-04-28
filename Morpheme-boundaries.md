
## Infer from labelling form?

1. check start of form against list of possible prefixes
2. check remaining stem against list of simplex verbs
3. if remaining stem starts with vowel, check against simplex verbs stripped of breathing

## Possible prefixes

List of prefix candidates is in `compounding-prefixes.txt`

Use `morphemebounds.jl` script to split up verbs between compounds and simplex

Map simplex entries to their labels: this is in `simplex.txt`

### TBD: requiring manual disambiguation

- ἀμφ and ἀν require manual disambiguation
- ἀπ
- αντιόω