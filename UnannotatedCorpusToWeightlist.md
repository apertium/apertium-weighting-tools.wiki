#### unannotated-corpus-to-weightlist
##### Methodology
To generate a tagged corpus similar to that used in the
`annotated-corpus-to-weightlist` method, the script will:
- analyze a raw corpus using a compiled unweighted dictionary.
- make use of a constraint grammar to discard immpossible analyses or
select certain ones.
- write all the possible analyses to a file using the following
format for each line `^surface_form/analyzed_form$`.
- use the `annotated-corpus-to-weightlist` to estimate a weightlist.

##### Usage
```
usage: unannotated-corpus-to-weightlist [-h] INPUT_FILE CORPUS CONSTRAINT_GRAMMAR_FILE OUTPUT_WEIGHTED_REGEX DEFAULT_WEIGHTLIST

generate a regex weightlist given an un-annotated corpus

positional arguments:
INPUT_FILE      the input compiled dictionary (a finite state transducer)
CORPUS  the large un-annotated corpus
CONSTRAINT_GRAMMAR_FILE         the constraint grammar to filter the analyses
OUTPUT_WEIGHTED_REGEX   the output weightlist in XEROX regex format
DEFAULT_WEIGHTLIST      the default fallback weightlist in XEROX regex format

optional arguments:
    -h, --help: show this help
```

##### Example
TODO

##### Future work
- Perform a thorough error analysis

