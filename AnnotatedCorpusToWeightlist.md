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
```
usage: annotated-corpus-to-weightlist [-h] [--tag_weightlist TAG_WEIGHTLIST]
                                      [--default_weightlist DEFAULT_WEIGHTLIST]
                                      TAGGED_CORPUS ANALYSIS_WEIGHTLIST

generate a regex weightlist given an annotated corpus.

positional arguments:
  TAGGED_CORPUS         input tagged corpus
  ANALYSIS_WEIGHTLIST   output weightlist for specific analyses

optional arguments:
  -h, --help            show this help message and exit
  --tag_weightlist TAG_WEIGHTLIST
                        output weightlist for specific tags
  --default_weightlist DEFAULT_WEIGHTLIST
                        output weightlist for out-of-corpus analyses

If the three weightlists are used then the analyses will be prioritized
according to: The unigram counts of analyses found in the tagged corpus, The
number of times the tag of an unweighted analyses was found in the tagged
corpus, Laplace smoothed weight for remaining unweighted analyses.

```
##### Example
TODO
##### Limitations
- The `--tag_weightlist` seems to be slow since it envolves the
composition of the original fst with a regexp-fst in the form [?*<tag>].

##### Future work
- Make use of advanced techniques other than the unigram counts
(example: n-grams).
