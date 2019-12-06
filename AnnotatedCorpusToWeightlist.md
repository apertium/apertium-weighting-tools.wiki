#### annotated-corpus-to-weightlist
##### Methodology
Generate a weightlist given an annotated corpus.
The annotated corpus is in form `^surface_form/analyzed_form$`.
The script will estimate the weight for the analyzed form by
calculating the probability of the analysis in the corpus.
`P(analysis) = Count(analysis) / size of corpus`
This model acts as a benchmark model for the other unsupervised
techniques.

To account for the OOV analyses, laplace smoothing is used such that:
- the weight for analyses that aren't part of the corpus is
`1 / (size of corpus + number of unique analysis in corpus + 1)`
- the weight for an analysis that is part of the corpus is
`(1 + Count(analysis)) / (size of corpus + number of unique analysis
in corpus + 1)`

A tweak to the weightlist generation (`--tag_weightlist`) was also
added to give priority to analyses with tags that are common in the
corpus.
i.e: If the noun `<n>` tag is highly probable in the corpus then we
might want to weight OOV analyses with a <n> tag with a lower weight
(higher probablility).
However, using the tag weightlist won't make the weights
probabilistic.

##### Usage
TODO: PRINT USAGE

##### Example
TODO
##### Limitations
- The `--tag_weightlist` seems to be slow since it envolves the
composition of the original fst with a regexp-fst in the form [?*<tag>].

##### Future work
- Make use of advanced techniques other than the unigram counts
(example: n-grams).
