# apertium-weighting-tools
The project aims at implementing a set of algorithms for weighting transducers.

- [apertium-weighting-tools](#apertium-weighting-tools)
  * [Dependencies](#dependencies)
  * [Models]
    + [Weightlist generation algorithms]
      - [annotated-corpus-to-weightlist](https://github.com/apertium/apertium-weighting-tools/wiki/AnnotatedCorpusToWeightlist)
      - [unannotated-corpus-to-weightlist](https://github.com/apertium/apertium-weighting-tools/wiki/UnannotatedCorpusToWeightlist)
      - [equal-weightlist]
      - [analysis-length-reweight]
      - [w2v-weightlist]
  * [Evaluation]
  * [Appendix](#appendix)
    + [Xerox regexp](#xerox-regexp)

## Dependencies
**lt-weight**
- `lttoolbox`
- `hfst`

**Most of the weighting scripts**
- `python3`

**Word2vec scripts**
- `tqdm` (A python package for showing the progress)
- `gensim` (A python package for training word2vec models)

`pip install tqdm gensim`

**Evaluation scripts**
- `tabulate`
(A python package for generating evaluation results in Markdown table format)

`pip install tabulate`

## Appendix
### Xerox regexp
After a series of shot-gun debugging, I found this file
(ftp://ftp.cis.upenn.edu/pub/cis639/public_html/docs/xfst.html)
and it was a great help in understanding how to use XEROX regexp
-especially the `Commands <-> RE operators` section.