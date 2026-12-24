# Step 2: signal-level QC

Having completed [Step 1](../p1/index.md), the `harm1.lst` sample list should now describe a dataset that has
consistent channel and annotation labels, consistent annotation
formats (standard `.annot`) and nominally consistent units, sample rates and
referencing.   We can now move on to look at the contents of the EDFs:

 - to describe and handle [recordings with gaps](edfd.md)

 - to identify likely [flat or duplicate signals](dupes.md)

 - to generate some basic [signal summary statistics](stats.md)

 - to spot and fix issues with [EEG polarity](pol.md)
 
Before embarking on these steps, let's check that the harmonization
steps have run as expected, by re-running the `HEADERS` and `ANNOTS`
commands (note: we put these in single-quotes after `-s` to stop the
shell from interpreting `&` as a flag to run a job in the background):

```{ .sh .codeL }
luna harm1.lst -o out.db -s ' HEADERS & ANNOTS '
```

To view the output from `destrat`, we'll use the `--tabulate` option to
count the combinations of channels, units and sample rates.  As there are
more than 100 combinations here (57 channels, each with a `PDIM` and an
`SR` value), `destrat` first asks us to confirm with `--tabulate-all`:

```{ .sh .codeL }
destrat out.db +HEADERS -r CH -v SR PDIM --tabulate
```
```
destrat: tabulation would produce 114 groups; this may be a continuous value; re-run with --tabulate-all to confirm
```

```{ .sh .codeL }
destrat out.db +HEADERS -r CH -v SR PDIM --tabulate --tabulate-all
```

```
CH    _METRIC  _VALUE  _N
Fp1   PDIM     uV      20
Fp1   SR       128     20
Fp2   PDIM     uV      20
Fp2   SR       128     20
AF3   PDIM     uV      20
AF3   SR       128     20
AF4   PDIM     uV      20
AF4   SR       128     20
F7    PDIM     uV      20
F7    SR       128     20
F5    PDIM     uV      20
F5    SR       128     20
F3    PDIM     uV      20
F3    SR       128     20
F1    PDIM     uV      20
F1    SR       128     20
F2    PDIM     uV      20
F2    SR       128     20
F4    PDIM     uV      20
F4    SR       128     20
F6    PDIM     uV      20
F6    SR       128     20
F8    PDIM     uV      20
F8    SR       128     20
FT7   PDIM     uV      20
FT7   SR       128     20
FC5   PDIM     uV      20
FC5   SR       128     20
FC3   PDIM     uV      20
FC3   SR       128     20
FC1   PDIM     uV      20
FC1   SR       128     20
FC2   PDIM     uV      20
FC2   SR       128     20
FC4   PDIM     uV      20
FC4   SR       128     20
FC6   PDIM     uV      20
FC6   SR       128     20
FT8   PDIM     uV      20
FT8   SR       128     20
T7    PDIM     uV      20
T7    SR       128     20
C5    PDIM     uV      20
C5    SR       128     20
C3    PDIM     uV      20
C3    SR       128     20
C1    PDIM     uV      20
C1    SR       128     20
C2    PDIM     uV      20
C2    SR       128     20
C4    PDIM     uV      20
C4    SR       128     20
C6    PDIM     uV      20
C6    SR       128     20
T8    PDIM     uV      20
T8    SR       128     20
TP7   PDIM     uV      20
TP7   SR       128     20
CP5   PDIM     uV      20
CP5   SR       128     20
CP3   PDIM     uV      20
CP3   SR       128     20
CP1   PDIM     uV      20
CP1   SR       128     20
CP2   PDIM     uV      20
CP2   SR       128     20
CP4   PDIM     uV      20
CP4   SR       128     20
CP6   PDIM     uV      20
CP6   SR       128     20
TP8   PDIM     uV      20
TP8   SR       128     20
P7    PDIM     uV      20
P7    SR       128     20
P5    PDIM     uV      20
P5    SR       128     20
P3    PDIM     uV      20
P3    SR       128     20
P1    PDIM     uV      20
P1    SR       128     20
P2    PDIM     uV      20
P2    SR       128     20
P4    PDIM     uV      20
P4    SR       128     20
P6    PDIM     uV      20
P6    SR       128     20
P8    PDIM     uV      20
P8    SR       128     20
PO3   PDIM     uV      20
PO3   SR       128     20
PO4   PDIM     uV      20
PO4   SR       128     20
O1    PDIM     uV      20
O1    SR       128     20
O2    PDIM     uV      20
O2    SR       128     20
AFZ   PDIM     uV      20
AFZ   SR       128     20
FZ    PDIM     uV      20
FZ    SR       128     20
FCZ   PDIM     uV      20
FCZ   SR       128     20
CZ    PDIM     uV      19
CZ    SR       128     19
CPZ   PDIM     uV      20
CPZ   SR       128     20
PZ    PDIM     uV      20
PZ    SR       128     20
POz   PDIM     uV      20
POz   SR       128     20
OZ    PDIM     uV      20
OZ    SR       128     20
FPZ   PDIM     uV      20
FPZ   SR       128     20
```

We see that with one exception (CZ), all channels are seen in all individuals, with the same set of labels applied;
CZ appears only in 19 of 20. 

---

For annotations, we can confirm that all labels have been mapped:

```{ .sh .codeL }
destrat out.db +ANNOTS -r ANNOT --tabulate
```

```
ANNOT    _N
Arousal  10
N2       20
N1       19
N3       19
R        19
W        19
```

That is, we see six distinct annotation labels; only half the sample
has `Arousal` annotations marked, but that reflects the original `v2`
data, rather than an issue with the steps we've run. 

We can now move to the [next step, looking at the gapped EDF+](edfd.md) files.
