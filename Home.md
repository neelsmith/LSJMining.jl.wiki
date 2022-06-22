

## Recognizing stems from patterns in LSJ markup

- nouns: [[Noun-stem-patterns]]
- adjectives: [[Adjective-stem-patterns]]
- verbs: [[Verb-stem-patterns]]


## Adverbs

This seems to get them:

```
filter(v) do m
       m.pos == "adv." &&
       isempty(m.itype ) &&
       ! endswith(m.lemma, "ως") &&
       ! endswith(m.lemma, "ῶς") 
end
```



## Morpheme boundaries in compound verbs

[[Morpheme-boundaries]]
