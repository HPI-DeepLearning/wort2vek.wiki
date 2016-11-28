## Current Models

Currently training on `20.614.679` (20M) sentences and `333.397.520` (330M) words.

### Evaluation

### 

## Next steps

We're building a training set in the manner of Mikolov et al.

### Semantic

Is not specific to German. We want to use **DBpedia** to obtain many of the following relationships (?).

- [ ] Capitals of German federal states
- [ ] Country - Capital
- [ ] Country - Currency
- [ ] Country - Language
- [ ] Country - head of state
- [ ] Country - Demomym
- [ ] Company - Product
- [ ] Company - CEO
- [ ] Famous person - job
- [ ] Man-Woman

### Syntactic

Is hard for German:

#### Adjectives

- [ ] Opposites (_groß_ ➝ _klein_)
- [ ] Positive ➝ Comparative (_groß_ ➝ _größer_)
- [ ] Positive ➝ Superlative (_groß_ ➝ _größten_)

#### Nouns

In German, we have **four cases**. We think it's only possible to learn the relationship between nominative and genitive. The rest is too often too close to either the singular or the plural.

- [ ] Singular ➝ Plural (_Buch_ ➝ _Bücher_)
- [ ] Declension
      - [ ] nominativ ➝ genitiv (_Buch ➝ Buches_)



- _Buch, Buches, Buch, Buch_
- _Mensch, Menschen, Menschen, Menschen_
- _Gedanke, Gedankens, Gedanken, Gedanken_
- _Junge, Jungens, Jungen, Jungen_
- _Katze, Katze, Katze, Katze_

#### Verbs

With verbs there is a lot. We have 

- 2 participles
- 6 persons (3 singular, 3 plural)
- three tenses
- 2 subjunktives (_denke, dächte_)

Also here the syntax requires auxiliary words like _haben_, and _würde_. E.g.

- _habe gedacht_ (_perfect_/_Perfekt_ )
- _hatte gedacht_ (_past perfect_/_Plusquamperfekt_)
- _werde denken_ (_Futur I_)
- _werde gedacht haben_ (_Futur II_)

For now:

- [ ] infinitive ➝ passive participle (_denken_ ➝ _gedacht_)
- [ ] infinitive ➝ present
      - [ ] 1st person (_denke_)
      - [ ] 2nd person (_denkst_)
      - [ ] 3rd person (_denkt_)
- [ ] infinitive ➝ past
      - [ ] 1st person (_dachte_)
      - [ ] 2nd person (_dachtest_)
      - [ ] 3rd person (_dachte_)