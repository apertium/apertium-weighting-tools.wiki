#### lt-weight

##### Methodology
Add weights to a compiled dictionary using a set of weightlists.
- The weightlists are written as Xerox regexp which is more powerful
than using weighted string pairs as it permits matching all analyses
of certain prefixes, suffixes.
BUT, take care when using complex regexp since composing a transducer
with a complex regexp transducer is time and memory consuming
(TODO: WHAT IS THE EXACT COMPLEXITY?)
- The script can make use of a sequence of a weightlists and it
considers each weightlist to be a fallback one for paths that weren't
weighted by the preceding weightlist.
- It's also advised to use a default weightlist - in the form
`[?*]::LARGE_WEIGHT` - as the last weightlist  such that paths that
weren't part of any of the weightlists aren't dropped from the final
composed transducer and are given large default weight.
- Note: The script makes use of composition of weighted FSTs using
`hfst-compose` and assumes that the weights belong to a tropical
semi-ring.
So, if the input fst had a path mapping `cat` to `dog` with a weight
of `1` and the weightlist was in form `[d o g]::2` then the weighted
fst will map `cat` to `dog` with a weight of `3 (1+2)`
TODO: SO?? ADVANTAGE IN ANY WAY?

##### Usage
```
usage: lt-weight [-h] INPUT_FILE OUTPUT_FILE WEIGHTED_REGEXP_FILES

weight a dictionary file using multiple regexp weightlists sequentially

positional arguments:
INPUT_FILE      the input compiled dictionary (a finite state transducer)
OUTPUT_FILE     the weighted dictionary (a finite state transducer)
WEIGHTED_REGEXP_FILES   the weighted weightlists in XEROX regexp format

optional arguments:
    -h, --help: show this help

```
##### Example
For the ambiguous English word `saw`, `apertium-eng` already gives it
four distinct morphological analyses:


`^saw/saw<n><sg>/saw<vblex><inf>/saw<vblex><pres>/saw<vblex><imp>/see<vblex><past>$`
Let's assume we want to priortize the analyses as follows:
1) `^saw/see<vblex><past>$` as the verb see is somehow common in
language.
2) `^saw/saw<n><sg>$` as it's both a popular movie and a useful tool.
3) `^saw/saw<vblex><imp>$` as imperative verbs seem to occur a lot in
the linguist's opinion.
4) Any other possible should be given high default weight.

```
$ cat saw.att 
0       1       s       s
1       2       a       a
2       3       w       w
3       9       ε       <n>
9       8       ε       <sg>
3       6       ε       <vblex>
6       8       ε       <inf>
6       8       ε       <pres>
6       8       ε       <imp>
1       4       a       e
4       5       w       e
5       7       ε       <vblex>
7       8       ε       <past>
8

$ lt-comp lr saw.att saw.bin
main@standard 10 13

$ echo '[s e e %<vblex%> %<past%>]::1' > wl1
$ echo '[s a w %<n%> %<sg%>]::2' > wl2
$ echo '[?* %<vblex%> %<imp%>]::3' > wl3
$ echo '[?*]::4' > wl4

$ ./lt-weight saw.bin weighted_saw.bin wl1 wl2 wl3 wl4
Reading from /tmp/tmp.mOItp9wzUO/transducer.hfst and
/tmp/tmp.mOItp9wzUO/weighted-regexp.hfst, writing to
/tmp/tmp.mOItp9wzUO/weighted-transducer.hfst
Composing text(/tmp/tmp.mOItp9wzUO/transducer.att) and xre(?)...
Reading from /tmp/tmp.mOItp9wzUO/transducer.hfst and
/tmp/tmp.mOItp9wzUO/weighted-regexp.hfst, writing to
/tmp/tmp.mOItp9wzUO/weighted-transducer.hfst
Composing text(/tmp/tmp.mOItp9wzUO/transducer.att) and xre(?)...
Reading from /tmp/tmp.mOItp9wzUO/transducer.hfst and
/tmp/tmp.mOItp9wzUO/weighted-regexp.hfst, writing to
/tmp/tmp.mOItp9wzUO/weighted-transducer.hfst
Composing text(/tmp/tmp.mOItp9wzUO/transducer.att) and xre(?)...
Reading from /tmp/tmp.mOItp9wzUO/transducer.hfst and
/tmp/tmp.mOItp9wzUO/weighted-regexp.hfst, writing to
/tmp/tmp.mOItp9wzUO/weighted-transducer.hfst
Composing text(/tmp/tmp.mOItp9wzUO/transducer.att) and xre(?)...
main@standard 10 13

$ echo 'saw' | lt-proc weighted_saw.bin -W


^saw/see<vblex><past><W:1.000000>/saw<n><sg><W:2.000000>/saw<vblex><imp><W:3.000000>/saw<vblex><pres><W:4.000000>/saw<vblex><inf><W:4.000000>$
```

**Note**:
- wl1 and wl2 can be merged into a single weightlist since they
aren't actually acting as fallback for each other.
- On the other hand, if wl3 and wl4 were merged into a single
weightlist then the analysis `saw<vblex><imp>` would actually be
added twice to the weighted transducer with two different weights 3
and 4!