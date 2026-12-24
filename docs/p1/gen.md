# 1.7. Generating the new sample-list

Now that the issues of heterogeneous [file formats](filefix.md) and
other conventions (including [EDF record size](recsize.md),
[channel](chs.md) and [annotation](anns.md) properties) have been
largely been resolved, we can now move on to look in more detail at
the actual _information content_ of the dataset.

Specifically, from following the previous steps, we've populated the
`work/harm1` folder with an EDF and a single `.annot` file for each
individual:

```{ .sh .codeL }
ls work/harm1/
```
```
F01.annot	F06.annot	M01.annot	M06.annot
F01.edf		F06.edf		M01.edf		M06.edf
F02.annot	F07.annot	M02.annot	M07.annot
F02.edf		F07.edf		M02.edf		M07.edf
F03.annot	F08.annot	M03.annot	M08.annot
F03.edf		F08.edf		M03.edf		M08.edf
F04.annot	F09.annot	M04.annot	M09.annot
F04.edf		F09.edf		M04.edf		M09.edf
F05.annot	F10.annot	M05.annot	M10.annot
F05.edf		F10.edf		M05.edf		M10.edf
```

We'll `--build` a sample list for these harmonized files:

```{ .sh .codeL }
luna --build work/harm1 > harm1.lst
```
```
wrote 20 EDFs to the sample list
  20 of which had 1 linked annotation files
```

---

We can confirm that all steps proceeded as expected, e.g. via the `--validate` command again:
```{ .sh .codeL }
luna --validate --options slist=harm1.lst
```
```
  validating files in sample list harm1.lst

  all good, no problems detected in 20 observations scanned
```

Alternatively, the
[`DESC`](https://zzz.bwh.harvard.edu/luna/ref/summaries/#desc) command
is useful to check a new project (and will report any issues with
invalid files by stopping with an error message):

```{ .sh .codeL }
luna harm1.lst -o out.db -s DESC table
```

The `table` option saves the `DESC` output to the database, which we can then
summarize with `destrat`:

```{ .sh .codeL }
destrat out.db
```
```
--------------------------------------------------------------------------------
out.db: 1 command(s), 20 individual(s), 10 variable(s), 2624 values
--------------------------------------------------------------------------------
  command #1:    c1    2026-12-12 16:29:21    DESC    sig=* table
--------------------------------------------------------------------------------
distinct strata group(s):
  commands      : factors           : levels        : variables
----------------:-------------------:---------------:---------------------------
  [DESC]        : .                 : 1 level(s)    : EDF_TYPE NA NS NSEGS REC_DUR_HMS
                :                   :               : START_TIME
                :                   :               :
  [DESC]        : ANNOT             : 7 level(s)    : DUR N
                :                   :               :
  [DESC]        : CH                : 57 level(s)   : PDIM SR
                :                   :               :
----------------:-------------------:---------------:---------------------------
```

The baseline (one row per individual) output:

```{ .sh .codeL }
destrat out.db +DESC
```
```
ID    EDF_TYPE  NA  NS  NSEGS  REC_DUR_HMS  START_TIME
F01   EDF+D     7   57  30     03:00:30     22:00:00
F02   EDF       6   57  1      07:10:33     22:00:00
F03   EDF       5   57  1      07:15:24     22:00:00
F04   EDF       5   57  1      07:18:42     22:00:00
F05   EDF       5   57  1      07:28:26     22:00:00
F06   EDF       5   57  1      06:48:30     22:00:00
F07   EDF       6   57  1      07:52:06     22:00:00
F08   EDF       6   57  1      07:01:25     22:00:00
F09   EDF       6   57  1      06:29:53     22:00:00
F10   EDF+D     7   57  3      07:40:46     22:00:00
M01   EDF       6   57  1      07:18:05     22:00:00
M02   EDF       6   57  1      07:22:43     22:00:00
M03   EDF       5   57  1      07:49:00     22:00:00
M04   EDF       5   56  1      07:55:32     22:00:00
M05   EDF       5   57  1      07:46:45     22:00:00
M06   EDF       5   57  1      07:36:44     22:00:00
M07   EDF       5   57  1      08:19:20     22:00:00
M08   EDF       5   57  1      08:11:00     22:00:00
M09   EDF       6   57  1      08:08:32     22:00:00
M10   EDF+D     7   57  2      07:25:36     22:00:00
```

Counting the number of individuals with each channel:

```{ .sh .codeL }
destrat out.db +DESC -r CH --tabulate
```
```
CH    _N
Fp1   20
Fp2   20
AF3   20
AF4   20
F7    20
F5    20
F3    20
F1    20
F2    20
F4    20
F6    20
F8    20
FT7   20
FC5   20
FC3   20
FC1   20
FC2   20
FC4   20
FC6   20
FT8   20
T7    20
C5    20
C3    20
C1    20
C2    20
C4    20
C6    20
T8    20
TP7   20
CP5   20
CP3   20
CP1   20
CP2   20
CP4   20
CP6   20
TP8   20
P7    20
P5    20
P3    20
P1    20
P2    20
P4    20
P6    20
P8    20
PO3   20
PO4   20
O1    20
O2    20
AFZ   20
FZ    20
FCZ   20
CZ    19
CPZ   20
PZ    20
POz   20
OZ    20
FPZ   20
```

and with each annotation:

```{ .sh .codeL }
destrat out.db +DESC -r ANNOT --tabulate
```
```
ANNOT      _N
Arousal    10
N1         20
N2         20
N3         20
R          20
W          20
edf_annot  3
```

(Note: an EDF annotation channel is present because all EDF+ files
need at least one `EDF Annotations` channel to hold the time-track.)

---

We can now use the `harm1.lst` when embarking on the [next
phase](../p2/index.md) of QC.

