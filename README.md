# Reproducing data in "The zona incerta negatively regulates the red nucleus during movement cued by sound signals" with a random number generator

**Paper.** Chen L., Wang X., Liu H., He C., Chen A. P. F., Chen L., Kim T. A., Xiong Q. "The zona
incerta negatively regulates the red nucleus during movement cued by sound signals." *PLOS
Biology* 2025; 23(4): e3003092.
[doi:10.1371/journal.pbio.3003092](https://doi.org/10.1371/journal.pbio.3003092) ·
[Europe PMC](https://europepmc.org/article/PMC/PMC12002635). SUNY Stony Brook.


**Dataset.** The S1 Data workbook (`pbio.3003092.s009.xlsx`) has one sheet per figure panel; each
figure legend ends "Underlying data can be found in the S1 Data". The Data Availability statement
says "All relevant data are within the paper and its Supporting Information files". Three places in
it are transcribed here:

| file | sheet / rows | published as |
|---|---|---|
| `sfig5c_latency.csv` | `SFig5C`, 30 values | "latency(n = 30)": opto-tagging latencies of 30 PV neurons (S5 Fig C) |
| `sfig8_evidence_strength.csv`, `es1_row23` | `SFig8A` row 23, 61 values | "evidencestrenght =1": preference index of the n = 61 neurons (S8 Fig B) |
| `sfig8_evidence_strength.csv`, `es0_row26` | `SFig8A` row 26, 61 values | "evidencestrenght =0", same neurons |
| `sfig8_evidence_strength.csv`, `fig1c_row5` | `Fig1C` row 5, 61 values | under "Mean" of "Example Neuronal Traces" (Fig 1C) |

## Important

Findings discussed in this README file are presented for informational purposes only. Nothing shown or expressed is intended to be an accusation of misconduct against any party, nor should be used in place of an independent investigation by responsible authorities. We believe the material included here is accurate; however, this material has not been independently verified, audited, or tested. We cannot and do not guarantee that it is error-free. Everything here is based on publicly available information, which may be incomplete or in error. Additional information, such as raw data or clarification by the authors, could affect the information presented and any concerns expressed. So far as we know, none of the authors involved in the production of this material have any financial conflicts of interest with the research or researchers discussed.

## Finding

**212 cells** are MATLAB's default random stream, scaled, with one value shifted by exactly 3:

```matlab
rng('default')                     % or a fresh MATLAB session (Mersenne Twister, seed 5489)
u = rand(182, 1);                  % one stream, drawn once, in order
s5c = 10*u(1:30);  s5c(2) = s5c(2) + 3;   % SFig5C latencies: uniform 0-10 ms, neuron 2 + 3 ms
es1 = 0.25*u(61:121);                     % SFig8A row 23 (61 values)
es0 = [0.187570125766735; 0.195*u(123:182)];  % SFig8A row 26; first value is a literal, not from the stream
fig1c_row5 = es0;                         % Fig1C row 5 is an exact copy of SFig8A row 26
disp([s5c(:); es1(:); es0(:); fig1c_row5(:)])  % all 212 generated cells
```

- **SFig5C, 30 of 30.** 29 values are `10*rand` exactly. Neuron 2 is 12.0579…, which is
  `10*rand` (9.0579…) plus exactly 3.000000000. It is the only value above 10 ms.
- **SFig8A row 23, 61 of 61:** `0.25*rand`, draws 60-120.
- **SFig8A row 26, 60 of 61:** `0.195*rand`, draws 122-181. The first value (0.187570…) is not
  reproduced.
- **Fig1C row 5, 61 of 61:** byte-identical to SFig8A row 26.
- The blocks come from one stream in order. Draws 30-59 and 121 were not found in the workbook.

Run `python replay.py` (NumPy only), or `octave replay.m` / MATLAB. `replay.py` writes `compare.csv`
and exits non-zero on any mismatch:

    SFig5C latency, 30 neurons                  30 of  30 reproduced
    SFig8A row 23 (ES = 1), 61 values           61 of  61 reproduced
    SFig8A row 26 (ES = 0), values 2-61         60 of  60 reproduced
    Fig1C row 5 = SFig8A row 26, 61 values      61 of  61 reproduced

## The published figures are not plotted from these cells (`python checks.py`, needs scipy)

Unlike PMC10636191, these generated cells do **not** reproduce the published panels. The figures
look like real data; the S1 Data cells for them do not.

1. **S8 Fig B** (`published_S8B.png`) shows the preference index at evidence strength 1 and 0,
   "n = 61 neurons … paired t-test; p = 0.883".

   | | low | Q1 | median | Q3 | high |
   |---|---|---|---|---|---|
   | ES = 1, published | −0.19 | 0.06 | 0.16 | 0.26 | 0.50 |
   | ES = 1, S1 Data   |  0.00 | 0.06 | 0.13 | 0.19 | 0.25 |
   | ES = 0, published | −0.35 | 0.03 | 0.12 | 0.36 | 0.71 |
   | ES = 0, S1 Data   |  0.00 | 0.04 | 0.08 | 0.14 | 0.19 |

   The S1 Data rows have no negative values, and a paired t-test on them gives p = 0.0046, not
   0.883. (Published values read off the figure, ±0.01.)
2. **S5 Fig C** (`published_S5C.png`) shows latencies on a ~1 ms grid (about 1.5, 2.5 … 8.5 ms),
   about 12 neurons near 1.5 ms, and one neuron at ~12.5 ms (neuron ~21). The S1 Data values are
   continuous on 0-10 ms, none within 0.05 ms of 1.5, and the one above 10 ms is neuron 2. The
   legend states latencies "< 10 ms"; the +3 shift gives the S1 Data a single value past 10 ms,
   as in the panel.
3. **Fig 1C** shows PSTH traces of ~25 time bins on a 0-30 spikes/s scale, with a clear
   contralateral rise. The 61-value row under "Mean" is the S8B evidence-strength-0 row, with
   values between 0 and 0.19.

## Not explained

- **Where the plotted data are.** The panels look like real recordings; their data are not in the
  S1 Data.
- **The first value of SFig8A row 26** (0.187570…), and draws 30-59 and 121.
- **Why the cells were generated.** Placeholders for panels whose data were not exported would fit
  most of it. The +3 shift, which matches the source to the panel's single >10 ms outlier, and the
  copy of an S8 row into Fig 1C need an explanation.

## Status

- Found with `rngdetect` version 0.1.0 (PMC Open Access supplementary-spreadsheet screen, 2026-11-10).
- The authors and the journal have not been contacted.
- This folder documents a reproducible numerical match and a mismatch between the S1 Data and the
  published panels. It does not establish how or why the values entered the S1 Data.

`sources/` (not committed) holds the S1 Data workbook, the S5 and S8 TIFFs, the Fig 1 JPEG and the
article's Europe PMC XML for local reference, all from the PMC Open Access bucket
(`pmc-oa-opendata`, MD5-checked).

## Related reproductions

- [Nature-Communications-2023-PMC10636191-10.1038--s41467-023-43066-9-striatal-latencies](https://github.com/Metascience-Observatory-Reproductions/Nature-Communications-2023-PMC10636191-10.1038--s41467-023-43066-9-striatal-latencies): Chen A. P. F., Chen L., Shi K. W., Cheng E., Ge S., Xiong Q., *Nature Communications* 2023, doi:10.1038/s41467-023-43066-9. Three shared authors (Allen P. F. Chen, Lu Chen, Qiaojie Xiong), same laboratory. Its Source Data has values from the same MATLAB default stream, and there they are what Supplementary Fig. 5g plots and tests.

## About this reproduction

This repository documents one paper. A short script reproduces values that the paper presents
as data or results exactly from a standard random-number generator with a well-known seed. The
scripts are self-contained (NumPy, and MATLAB/GNU Octave or R where the authors probably used
that language), so you do not need to trust any detection tool: run them and compare the output
with the published values.

The match was replayed independently and reviewed against the paper's text. The scripts
and this write-up were prepared with AI assistance (Claude); `replay.py` fails unless every
published cell is reproduced.

**Reading it.** A reproduced column shows that the published numbers equal a generator's
output. It does not show how they got there. There can be innocent explanations, such as a
placeholder table left in by mistake, a disclosed simulation we missed, or undisclosed
anonymisation. The sections above state what the paper says about the values and what is still
unexplained.

<!-- rngdetect-kit:start -->
## Generator details

Every block the `rngdetect` screen matched in this paper, with the call that regenerates it.
`rngdetect_replay_kit/` replays each block in a fresh session and checks it cell by cell against the
published values (`published_values.csv` gives each value's sheet and cell). The kit is
written automatically from the screen's fits and covers only those blocks; the sections above
cover the rest of the reproduction.

| block | where | Python (NumPy) | MATLAB / R | stream positions | values reproduced |
|---|---|---|---|---|---|
| F1B1 | pbio.3003092.s009.xlsx [Fig1C], row '0.187570125766735' | `np.random.seed(5489)`, then `0 + 0.195 * np.random.random_sample(182)` | `rng('default')`, then `0 + 0.195 * rand(182, 1)` | 122–181 | 60 of 60 |
| F2B1 | pbio.3003092.s009.xlsx [SFig5C], row '8.14723686393179' | `np.random.seed(5489)`, then `0 + 10 * np.random.random_sample(30)` | `rng('default')`, then `0 + 10 * rand(30, 1)` | 0–29 | 29 of 29 |
| F3B1 | pbio.3003092.s009.xlsx [SFig8A], row '0.187816764826413' | `np.random.seed(5489)`, then `0 + 0.25 * np.random.random_sample(121)` | `rng('default')`, then `0 + 0.25 * rand(121, 1)` | 60–120 | 61 of 61 |
| F3B2 | pbio.3003092.s009.xlsx [SFig8A], row '0.187570125766735' | `np.random.seed(5489)`, then `0 + 0.195 * np.random.random_sample(182)` | `rng('default')`, then `0 + 0.195 * rand(182, 1)` | 122–181 | 60 of 60 |

- **Stream positions** are 0-based draws after seeding. A block starting at position *k* takes
  the values that follow the first *k* draws; the code draws through the block's last position
  and keeps the block's slice (see `replay.py`).
- **Consecutive blocks.** Blocks under one seed whose positions follow on from each other are
  consistent with one run of the generator drawing them in order.
- **MATLAB.** `rng(seed); rand` gives the same stream as NumPy's `RandomState(seed).random_sample`;
  `rng('default')` is seed 5489. `replay.m` runs in MATLAB and in GNU Octave (Octave loads the
  MT19937 state file).
<!-- rngdetect-kit:end -->

## Files

| file | contents |
|---|---|
| `README.md` | the paper, the values, the generating recipe, checks, what is not explained, status |
| `*.csv` (other than `compare.csv`) | the published values, transcribed from the publisher's files |
| `replay.py` | regenerates the values with NumPy and compares every cell; exits non-zero on any mismatch |
| `replay.m` / `replay.R` | the same recipe in MATLAB/Octave or R |
| `checks.py` | internal-consistency checks that need no generator |
| `compare.csv` | published value, generated value (the generator's exact output) and diff (published − generated), written by `replay.py` |
| `sources/` | downloaded papers and data for local reference; not committed (see `.gitignore`) |
| `rngdetect_replay_kit/` | the `rngdetect` replay kit: `published_values.csv` (each matched value with its sheet and cell), `replay.py`, `replay.m` (MATLAB/Octave), and the `compare.csv` they write |

## Run

    pip install -r requirements.txt
    python replay.py
    python checks.py
    cd rngdetect_replay_kit && python replay.py && octave --no-gui --quiet replay.m

**Funding stated** (Funding statement). "This work was supported by the SUNY Stony Brook internal fund to Q.X., and the Thomas Hartman Center for Parkinson's Research to Q.X."
