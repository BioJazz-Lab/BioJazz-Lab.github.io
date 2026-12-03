+++
title = "Negative result: ipTM- and ipSAE-based screening fails to recover known SARS-CoV-2 ORF3a interactors"
date = 2026-12-03
description = "Across 1,388 Boltz-2 co-folding predictions, neither ipTM nor ipSAE separated curated ORF3a interactors from random human proteins. Every apparently positive signal traced to a length, construct, or baseline artifact — including one that passed every statistical gate we had set in advance."

[extra]
authors = "Song Feng · BioJazz Lab, Department of Biology, Baylor University"
version = "Version 1"
license = 'Released under <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.'
doi = "10.5281/zenodo.24792317"
+++

## Summary

In 1,388 completed Boltz-2 co-folding predictions across 21 independent GPU
runs, neither ipTM nor ipSAE separated curated SARS-CoV-2 ORF3a interactors from
randomly chosen human proteins. Every apparently positive signal we obtained
traced back to an artifact rather than to binding.

We built a 48-partner benchmark around ORF3a, whose interaction with the HOPS
subunit VPS39 is well documented in cell biology, and asked a question we
expected to be easy: can a modern co-folding model rank that partner above
noise? It cannot, under any of the four experimental designs we tried.

What failed, and how:

- **Absolute score ranking.** Curated partners scored at or below random
  proteins. Our first version of this claim was itself wrong — it was a
  chain-length artifact. After length matching, the two distributions overlap
  almost completely and VPS39 ranks 21st of 48.
- **Mutant-versus-wild-type differencing.** A seven-residue alanine mutant
  produced a VPS39 ipTM drop no larger than the background of unrelated
  partners, with signs that disagreed between replicates.
- **Construct trimming.** Removing the sticky C-terminal tail did not rescue the
  signal. It moved the stickiness: the newly created free terminus contacted
  partners in 80% of structures, versus 26% when the same residues sat
  internally.
- **Orthologue differencing.** A SARS-CoV-2 versus SARS-CoV-1 comparison passed
  every statistical gate we had set in advance — VPS39 ranked 1 of 33, replicate
  correlation r = +0.800, z = +2.56 — and was still empty. Raw PAE shows **zero**
  inter-chain residue pairs below 10 Å between VPS39 and either bait. The
  reproducible difference was a difference between two predictions that contain
  no interface at all.

One result is positive and transferable: **ipSAE is the metric that tells you
when nothing is there.** It returned 0.007 for VPS39 and exactly 0.000 for two
other HOPS subunits, while ipTM assigned VPS39 0.444 and ranked it 21st of 48.
Reporting ipTM without an interface check is how a null result becomes a
publishable-looking hit.

## Background: the screen we were trying to justify

We wanted to run SARS-CoV-2 ORF3a against the entire human proteome — 20,654
proteins, 41,308 bait–partner pairs — with Boltz-2, and rank the output by
interface score. Before committing the compute we built a small benchmark to
answer one question: on a set of partners whose answer we already know, does the
score rank the true partners first?

ORF3a is a good test case. It is a 275-residue SARS-CoV-2 accessory protein, a
viroporin that sits in endosomal and lysosomal membranes, and its
best-characterised host interaction is with VPS39, a subunit of the HOPS
tethering complex. Blocking HOPS-dependent fusion of autophagosomes with
lysosomes is one of the clearest cell-biological phenotypes attributed to ORF3a.
If a co-folding model can find any ORF3a interaction, this is the one it should
find.

The benchmark is a sanity check, not a discovery experiment. A proteome-scale
screen is only worth running if the metric can pass it. This report is what
happened when the metric did not pass it, across four successive attempts to
make the test easier.

## Benchmark design

The panel is 48 human partners, each folded against each bait. Partners were
assigned to tiers before any prediction was run, so the ranking question is
decided in advance rather than after seeing scores.

| Tier | n | What it contains |
| --- | --- | --- |
| direct | 1 | VPS39 (886 aa) — the reported direct partner, the one hit the screen must find |
| complex | 5 | VPS11, VPS16, VPS18, VPS33A, VPS41 — the rest of HOPS |
| reported | 4 | TRIM59, HMOX1, ARL6IP6, ALG5 — hits from published SARS-CoV-2 interactome screens |
| context | 3 | STX17, RAB7A (same pathway), VPS33B (CHEVI paralogue, a near-negative) |
| random | 35 | Human proteins drawn without regard to ORF3a biology |

Partner length runs from 82 to 3,014 aa (median 469). This spread matters later:
it is the source of the first artifact we fell into, and it is the reason
out-of-memory dropout biases the comparison.

**Baits.** Four were built over the course of the project:

1. **3aCoV2-WT** — wild-type SARS-CoV-2 ORF3a, 275 aa.
2. **3aCoV2-7Ala** — seven residues (S171, W193, E209, V210, E215, I219, T220)
   mutated to alanine, intended as a binding-deficient control.
3. **Trimmed constructs B and C** — B = residues 1–238, C = residues 127–238,
   built to test whether a sticky terminus was driving the scores.
4. **3aCoV1-WT** — SARS-CoV-1 ORF3a, 274 aa (UniProt P59632), 72.7% identical to
   CoV-2 with 75 substitutions, 20 of them in residues 171–222.

**Replication.** Every comparison was run at least twice on independent GPU jobs
with independent diffusion seeds. This is the single most useful design decision
in the whole project: three of the four candidate findings died at the
replicate-agreement step, and the fourth died only because we checked the
structures underneath a result that replicated well.

**Pre-registered gates.** Before each comparison we fixed what would count:
replicate correlation above 0.5, the control ranking above the random-partner
null distribution, and — added after the second failure — a raw-PAE check that
the scored pair actually contains an interface. The gates are implemented in the
collection script, which refuses to rank anything when only one run is present.

## Result 1: ipTM tracks chain length, not biology

On the full 48-partner panel against wild-type ORF3a, averaged over three
independent runs, ipTM correlates with partner length at r = −0.536 (log length)
and shows no separation by tier.

<figure>
  <img src="fig1-iptm-vs-length.svg" alt="Scatter plot of mean ipTM against partner length on a log scale for 48 human partners. Known ORF3a partners lie inside the cloud of random proteins, and ipTM declines with length." style="width:100%;">
  <figcaption>Boltz-2 thorough profile, mean of 3 independent runs, SARS-CoV-2 ORF3a wild-type bait, 48 human partners.</figcaption>
</figure>

| Group | n | Median ipTM |
| --- | --- | --- |
| Curated (direct + complex + reported + context) | 13 | 0.430 |
| Random, all | 35 | 0.400 |
| Random, length-matched to the curated range (207–973 aa) | 15 | **0.453** |

Matched for length, the random partners score *higher* than the curated ones.
VPS39 — the partner the screen exists to find — ranks 21st of 48.

The top of the ranking is the clearest statement of the problem:

| Rank | Gene | Tier | Partner length | Mean ipTM |
| --- | --- | --- | --- | --- |
| 1 | UQCRHL | random | 91 aa | 0.667 |
| 2 | BGN | random | 368 aa | 0.638 |
| 3 | UQCRQ | random | 82 aa | 0.622 |
| 4 | TRMT112 | random | 125 aa | 0.590 |
| 5 | KCNE3 | random | 103 aa | 0.586 |
| 6 | ADORA2A | random | 412 aa | 0.554 |
| 7 | RAB29 | random | 203 aa | 0.543 |
| 8 | HMOX1 | reported | 288 aa | 0.539 |
| 21 | **VPS39** | **direct** | **886 aa** | **0.444** |

Five of the top seven are shorter than 210 residues. The bottom of the list is
the same rule in reverse: SEC16A (2,357 aa, 0.240), KMT2E (1,858 aa, 0.229),
GLIS3 (775 aa, 0.196).

This is a property of the metric, not of the model's chemistry. ipTM averages a
PAE-derived term over **all** inter-chain residue pairs. Residues nowhere near
the interface contribute terms near zero, so the average falls as the partner
grows. A long true partner and a short false one are not comparable on this
scale, and a ranked list across a length-heterogeneous proteome is dominated by
that term.

### A correction we had to make to ourselves

We first reported the opposite and stronger claim — that curated partners score
*below* random ones — and repeated it across several runs. That claim was wrong
in the same way, just in the other direction: our curated set is on average
longer than our random set, so the unmatched comparison penalised it. The honest
statement is the one above.

We report the error because it is the failure mode this whole document is about.
The same raw numbers supported a confident wrong conclusion twice, in opposite
directions, depending on a covariate nobody had looked at.

## Result 2: differencing a mutant against wild type does not rescue the signal

If absolute scores are confounded by length, the standard fix is to difference
them: score the same partner against a wild-type bait and a binding-deficient
mutant, and ask whether the true partner loses more than the background. Length
cancels exactly, because it is the same partner on both sides.

We built **3aCoV2-7Ala** and ran the full 48-partner panel against both baits in
replicate. The VPS39 drop does not stand out against the background of unrelated
partners, and its sign is not reproducible.

| Run | VPS39 ΔipTM (WT − 7Ala) | Median \|ΔipTM\| across the other 47 partners |
| --- | --- | --- |
| Construct B, replicate 1 | −0.118 | 0.074 |
| Construct B, replicate 2 | −0.029 | 0.057 |
| Construct C, replicate 1 | **+0.074** | 0.052 |
| Construct C, replicate 2 | −0.028 | 0.059 |

A control whose effect reverses sign between replicates of the same construct is
not measuring the mutation.

### The mutated residues are not where the contacts are

For each partner we counted how many of the seven mutated positions sit in the
predicted interface in the wild-type structures, and correlated that with the
ipTM change.

| How many 7Ala sites the partner contacts | n | Median ΔipTM |
| --- | --- | --- |
| 0 | 3 | +0.020 |
| about 1 | 6 | +0.051 |
| 2 or more | 39 | +0.001 |

The correlation across all 48 partners is r = **+0.053** — no relationship.
Worse, the partners that contact the mutated sites most are all random-tier:
CFAP251 (5.6 sites on average), ARHGEF12 (5.4), SMTNL1 (4.2), IGFN1 (4.1).
VPS39 contacts **1.1** of the seven sites on average. The mutation is being made
in a region that the model is docking random proteins against, and largely not
docking VPS39 against.

### Trimming the sticky region moves it rather than removing it

The contact maps pointed at the ORF3a C-terminal cytoplasmic region as the
universal docking site, so we built two trimmed baits to remove it. Across 470
wild-type structures per construct, the stickiness simply relocated to whatever
became terminal.

| Region (original ORF3a numbering) | Contact frequency in construct B | Contact frequency in construct C |
| --- | --- | --- |
| Residues 127–136 | 26% (internal in B) | **80%** (free N-terminus in C) |
| Residues 229–238 | **78%** (new C-terminus in B) | 70% |
| Cytoplasmic core 127–228 | 63% | 75% |

The same ten residues contact the partner in 26% of structures when they sit
inside the chain and in 80% when the cut makes them a free N-terminus — a
threefold change produced by the construct boundary, not by the partner. In
construct B, the newly created C-terminus became the single stickiest region at
78%, above the 63% core.

This is the result that closed off construct engineering as a solution. Trimming
a sticky terminus does not remove the artifact; it creates a new terminus that
behaves the same way. There is no construct boundary that is not a construct
boundary.

## Result 3: ipSAE says the interface is not there

ipSAE keeps only residue pairs whose predicted aligned error is below a cutoff
and sets its normalisation from the number of such pairs, so a prediction with
no confident inter-chain contacts scores at or near zero instead of at ipTM's
diluted middle. Running it over the same three wild-type benchmark runs
separates the panel cleanly — and puts the curated partners in the wrong half.

| Gene | Tier | Partner length | Min inter-chain PAE (Å) | Residue pairs < 10 Å | ipSAE |
| --- | --- | --- | --- | --- | --- |
| UQCRHL | random | 91 | 2.18 | 24,797 | 0.536 |
| KCNE3 | random | 103 | 1.96 | 21,457 | 0.530 |
| BGN | random | 368 | 4.83 | 53,823 | 0.480 |
| UQCRQ | random | 82 | 2.87 | 15,983 | 0.457 |
| TRMT112 | random | 125 | 2.67 | 30,658 | 0.430 |
| VPS16 | complex | 839 | 6.99 | 31,896 | 0.318 |
| HMOX1 | reported | 288 | 3.62 | 34,034 | 0.306 |
| RAB7A | context | 207 | 5.62 | 34,278 | 0.290 |
| STX17 | context | 302 | 8.43 | 5,240 | 0.091 |
| **VPS39** | **direct** | **886** | **10.50** | **139** | **0.007** |
| VPS11 | complex | 941 | 16.96 | **0** | **0.000** |
| VPS41 | complex | 854 | 16.10 | **0** | **0.000** |

VPS39 has 139 inter-chain residue pairs below 10 Å out of 243,650 possible —
0.06%. Two further HOPS subunits have exactly none. Fifteen of the 48 partners
score exactly 0.000.

In the independent SARS-CoV-2-versus-SARS-CoV-1 run, which used 50 diffusion
samples per pair and different seeds, VPS39 had **zero** qualifying pairs with
both baits (minimum inter-chain PAE 14.27 Å and 17.17 Å). VPS16, VPS33B and
STX17 were likewise empty in that run.

The practical point is the comparison between the two metrics on the same
prediction:

| Metric | VPS39 against wild-type ORF3a | What it suggests |
| --- | --- | --- |
| ipTM | 0.444, rank 21 of 48 | A middling but real-looking score |
| ipSAE | 0.007, rank 30 of 48 | No interface |

ipTM has no zero. Two predictions that both contain nothing can still differ by
0.1 in ipTM, and that difference is reproducible across seeds, because it
reflects how the two chains happen to be placed relative to each other rather
than whether they touch. This is exactly how an empty result acquires a p-value.

## Result 4: a comparison that passed every statistical gate and was still empty

This is the result we would have published if we had stopped where the
statistics said we could stop.

The design is the best-posed version of the differencing experiment. Instead of
an artificial alanine mutant, the two baits are natural orthologues: SARS-CoV-2
ORF3a and SARS-CoV-1 ORF3a, 72.7% identical. The VPS39 interaction is reported
for the CoV-2 protein and not for the CoV-1 protein, so a real signal should show
up as a CoV-2-minus-CoV-1 difference at VPS39 specifically. 96 pairs, 50
diffusion samples each, two independent replicate jobs.

Every gate we had set in advance passed.

| Gate, set before the run | Result | Pass? |
| --- | --- | --- |
| Replicate correlation of ΔipTM > 0.5 | r = **+0.800** (n = 33) | yes |
| VPS39 above the random-partner null | z = **+2.56** | yes |
| VPS39 ranks near the top | **rank 1 of 33** | yes |
| Sign consistent between replicates | +0.067 and +0.126, both positive | yes |
| Effect larger than replicate noise | Δ = +0.097 vs median replicate disagreement 0.036 | yes |

Then we looked at the structures underneath it.

**VPS39 has no interface with either bait.** Zero inter-chain residue pairs below
10 Å PAE with CoV-2 ORF3a; zero with CoV-1 ORF3a. ipSAE is exactly 0.000 on both
sides, so the ipSAE difference is exactly 0.000.

The +0.097 reproducible, pre-registered, rank-1 ipTM difference is a difference
between two predictions that contain no interface at all. It reproduces because
the model places two non-interacting chains in a consistent relative arrangement
given the same inputs, and that arrangement differs slightly between two baits
that differ by 75 residues. Nothing about it is noise in the statistical sense.
It is simply not a measurement of binding.

### Why we think this generalises

The arithmetic is unforgiving at screen scale. At 41,308 pairs, a z-threshold of
2.5 admits roughly 250 hits by chance. If the score being thresholded is, for a
large fraction of pairs, a reproducible function of chain geometry rather than of
contact, then replication does not thin that list — it stabilises it. A
validation set assembled from the top of such a list would reproduce beautifully
and contain nothing.

The gate we were missing is not statistical. No amount of replication, null
modelling or multiple-testing correction detects this failure, because the
quantity being tested is reproducible. Only looking at the predicted structure
detects it.

## Result 5: what the model does find — short hydrophobic proteins

The partners with real predicted interfaces form a coherent class, and it is not
a biological class.

| Gene | Length | What it is | ipSAE |
| --- | --- | --- | --- |
| UQCRHL | 91 aa | Ubiquinol–cytochrome c reductase hinge-like, mitochondrial | 0.536 |
| KCNE3 | 103 aa | Single-pass potassium channel regulatory subunit | 0.530 |
| UQCRQ | 82 aa | Complex III subunit VII, mitochondrial inner membrane | 0.457 |
| TRMT112 | 125 aa | Small tRNA methyltransferase subunit | 0.430 |
| BGN | 368 aa | Biglycan, leucine-rich repeat proteoglycan | 0.480 |

Four of the five are under 130 residues; three are membrane or
membrane-associated; all five are from the random tier. For UQCRHL, 24,797 of
25,025 possible inter-chain residue pairs — 99% — fall below 10 Å PAE. The model
is not predicting a contact patch, it is predicting the two chains as a single
confidently packed unit.

This is the behaviour you would expect from a model asked to co-fold a membrane
protein with a short hydrophobic chain, given no information about whether they
occur in the same compartment, at the same time, or at all.

### Shallow viral MSAs make it worse

ORF3a's multiple sequence alignment is 28 sequences deep (effective depth ≈ 6.3).
SARS-CoV-1 ORF3a is also 28 sequences — switching to a natural orthologue gained
no evolutionary information at all, which is itself worth recording, because
"use a real orthologue instead of a designed mutant" is reasonable advice that in
this case changed nothing.

Co-folding models lean heavily on coevolutionary signal for interface placement.
For a recently emerged viral accessory protein with 28 homologues and no paired
MSA across the host–virus boundary, there is no such signal. What remains is the
structural prior: hydrophobic things pack against hydrophobic things.

## Result 6: our own positive control was mis-sourced

Part-way through the project we went back to check where the seven-residue
construct had come from. It had not come from the VPS39 literature. We record the
trace because mis-sourcing a positive control is one of the ways a computational
screen fails, and it is not usually reported.

| Paper | What it actually shows | Mutant it uses |
| --- | --- | --- |
| [Miao et al., *Dev Cell* 2021;56:427–442.e5](https://doi.org/10.1016/j.devcel.2020.12.010) | ORF3a sequesters **VPS39**, blocking HOPS–STX17 assembly and autophagosome–lysosome fusion. SARS-CoV ORF3a fails to interact with HOPS. | — |
| [Walia et al., *Nat Commun* 2024;15:2053](https://doi.org/10.1038/s41467-024-46417-2) | ORF3a blocks lysosome function through the TBC1D5-dependent Rab7 cycle. | S171E / W193R |
| [Hartmann et al., *Nat Commun* 2025;16:4393](https://doi.org/10.1038/s41467-025-59475-x) | ORF3a drives **3a dense body** formation by remodelling trans-Golgi and early endosomal membrane. VPS39 and HOPS are not mentioned; autophagy is mentioned only to state that 3DB is distinct from it. | A SARS-CoV-1 sequence **swap**, not alanine |

Our seven positions — S171, W193, E209, V210, E215, I219, T220 — are the
CoV-2/CoV-1 differences in Hartmann's motif 3 (209, 210, 215, 219, 220) plus the
two residues (171, 193) that separate the 3DB-forming group of orthologues from
the non-forming group. They are a **3DB** construct. They were never validated as
a VPS39-binding-deficient construct by anyone.

Two further mismatches compound this:

- The overlap with the mutant used in the VPS39-adjacent literature is 2
  positions of 7, and even there the substitutions differ: S171E/W193R versus
  S171A/W193A.
- Hartmann's own construct swaps in the corresponding SARS-CoV-1 residues. We
  used alanine instead, because SARS-CoV-1 is a CDC select agent and the swap
  construct was not something we wanted to build. All-alanine is a third
  sequence — neither CoV-2 nor CoV-1 — and nobody has characterised it.

So **Result 2 was testing a construct that had no established relationship to the
interaction it was being used to perturb.** Its failure is not evidence against
the VPS39 interaction. It is evidence that we had built the wrong control, which
we did not discover until we read the source paper rather than our notes about
it.

This is also what motivated Result 4. Using SARS-CoV-1 ORF3a as the comparator
is well grounded: Miao et al. report directly that SARS-CoV ORF3a fails to
interact with HOPS or block autophagy. The orthologue comparison is the
experiment the literature actually supports. It too found nothing — but for
reasons that are about the method, not about the construct.

## Operational traps that change the answer

Three of these are pure engineering and would normally go in a methods appendix.
We put them in the results because each one silently changed a biological
conclusion.

### Out-of-memory failures are length-correlated dropout

Boltz prints `WARNING: ran out of memory, skipping batch` and continues. The
entire pair is discarded; the count surfaces only as `Number of failed examples:
N` at the end of the log. In the CoV-2/CoV-1 run, 27 and 25 pairs were lost from
the two replicates.

The pairs that fail are the long ones, and length is exactly the covariate that
confounds ipTM:

| | Median partner length | Max |
| --- | --- | --- |
| Partners retained | 340 aa | 886 aa |
| Partners lost to OOM | 1,251 aa | 3,014 aa |

13 of the 15 lost partners were random-tier. Comparing absolute ipTM between
tiers on the surviving set therefore compares a curated set against a random set
that has had its longest — and so lowest-scoring — members removed. We handle
this by length-matching every absolute comparison; within-partner differences are
unaffected, since both baits either survive or are lost together.

### The cause of the OOM was a flag, not the hardware

We initially attributed the failures to GPU architecture and chose hardware
accordingly. That was wrong. Boltz's `--max_parallel_samples` defaults to `None`,
meaning **all** diffusion samples are batched together, so peak memory scales as
samples × length². The same 1,161-residue complex runs comfortably at 5 samples
per batch and fails at 50 on any card we have. Setting
`--max_parallel_samples 5` removed the problem without changing the number of
samples drawn.

Anyone running Boltz at scale on long complexes should set this explicitly. The
default is a scaling trap, not a hardware limit.

### Progress is not linear when you pack jobs well

Our scheduler packs pairs into GPU bins with greedy longest-processing-time-first
scheduling weighted by length². That sorts the most expensive pairs to the front.
Extrapolating a completion time from the first fraction of a run therefore
overestimates the total badly — we did this once and planned around the wrong
number. Progress must be weighted by predicted cost, not counted in pairs.

### A note on the cluster

All runs were on Baylor's Kodiak cluster under OpenPBS. Two details cost us time:
PBS spools the job script at submission, so editing the script on disk does not
affect already-queued jobs; and a single H200 at concurrency 4 was roughly 6×
slower end-to-end than 8 Blackwell GPUs at concurrency 1 each.

## Methods

**Sequences.** SARS-CoV-2 ORF3a (275 aa) and SARS-CoV-1 ORF3a (UniProt P59632,
274 aa). Human partners by UniProt accession, canonical isoform. Pairwise
identity between the two ORF3a orthologues is 72.7% (75 substitutions, 20 within
residues 171–222).

**MSAs.** Generated once per chain with ColabFold's MMseqs2-GPU search against
`uniref30_2302` and `colabfold_envdb_202108`, monomer workflow, then paired by
Boltz at prediction time. Bait MSA depth: 28 sequences for both orthologues.

**Structure prediction.** Boltz-2 (v2.2.1), PyTorch 2.15.0, on NVIDIA Blackwell
and H200 GPUs under OpenPBS. Profiles used:

| Profile | Recycling steps | Diffusion samples | Sampling steps |
| --- | --- | --- | --- |
| fast | 1 | 1 | 100 |
| default | 3 | 1 | 200 |
| thorough | 10 | 5 | 200 |
| custom (CoV-1 comparison) | 3 | 50 | 100 |

`--max_parallel_samples 5` on all 50-sample runs. Results reported here come from
the `thorough` profile (three runs) and the 50-sample `custom` profile (two
runs); earlier `fast` and `default` runs were used for scheduling calibration
only.

**Metrics.** ipTM and pTM as reported by Boltz in
`confidence_*_model_0.json`. ipSAE computed from the model's PAE matrix
(`pae_*_model_0.npz`) using the `ipsae_d0res` formulation of Dunbrack (2025), at
a PAE cutoff of 10 Å unless stated. Interface contact counts are the number of
inter-chain residue pairs with PAE below 10 Å, out of
`len(bait) × len(partner)`.

**Residue-level contact analysis.** CA–CA distances from the predicted mmCIF,
inter-chain contacts at 8 Å, tallied across all diffusion samples of all partners
(470 wild-type structures per construct for the B/C comparison).

### ipSAE implementation and its validation

We reimplemented ipSAE to run from the PAE matrix and the two chain lengths
alone, with no coordinate parsing, so that it can be applied to tens of thousands
of pairs without touching structure files:

```python
def calc_d0(L):
    L = np.maximum(26.0, np.asarray(L, dtype=float))
    return np.maximum(1.0, 1.24 * (L - 15.0) ** (1.0 / 3.0) - 1.8)

def ipsae_from_pae(pae, len1, len2, pae_cutoff=10.0):
    n = len1 + len2
    a = slice(0, len1); b = slice(len1, n)
    best = 0.0
    for rows, cols in ((a, b), (b, a)):
        sub = pae[rows, cols]
        valid = sub < pae_cutoff
        n0 = valid.sum(axis=1)
        d0 = calc_d0(n0)[:, None]
        term = np.where(valid, 1.0 / (1.0 + (sub / d0) ** 2), 0.0)
        s = np.where(n0 > 0, term.sum(axis=1) / np.maximum(n0, 1), 0.0)
        if s.size: best = max(best, float(s.max()))
    return best
```

It was validated against the reference `ipsae.py` (Dunbrack, v4, 2026-01-03) on
38 predicted complexes spanning the full score range, from zero-interface cases
to the strongest interface in the panel.

| Check | Comparisons | Result |
| --- | --- | --- |
| `ipSAE` (max row), cutoffs 10 / 15 / 20 Å | 114 | max absolute difference 4.9 × 10⁻⁷; Pearson r = 1.0000000000; 0 differences above 10⁻⁶ |
| Both asymmetric chain directions | 228 | 0 differences above 10⁻⁶ |
| Zero-interface cases at cutoff 10 Å | 12 of 38 | reproduced as exactly 0.000000 |

The residual of 4.9 × 10⁻⁷ is the reference script's six-decimal printing, not an
algorithmic difference. Two specific failure modes were checked explicitly: the
reference writes three ipSAE variants (`ipSAE`, `ipSAE_d0chn`, `ipSAE_d0dom`) and
only the first is `ipsae_d0res` — on the same row these read 0.569, 0.693 and
0.670, so reading the wrong column gives a plausible-looking wrong number with no
error; and because the `max` of the two asymmetric directions would mask a
chain-ordering bug, the two directions were compared separately.

Our implementation does **not** reproduce the reference's pDockQ, pDockQ2, LIS,
or the `d0chn` / `d0dom` variants, all of which require coordinates.

## What we conclude, and what we are not claiming

**We did not run the 41,308-pair screen.** The benchmark exists to decide whether
that screen is worth its compute, and it decided against.

### What we are not claiming

- Not that ORF3a does not bind VPS39. The cell-biological evidence
  ([Miao et al. 2021](https://doi.org/10.1016/j.devcel.2020.12.010)) is
  unaffected by anything here. Our result is about a prediction method, not about
  the biology.
- Not that Boltz-2 is a poor model. We tested one hard case: a viral membrane
  protein with a 28-sequence MSA against single human chains, with no
  complex-aware input, no membrane, and no partner-side context.
- Not that co-folding cannot be used for interaction screening in general.
  Published successes exist. They tend to involve globular proteins with deep
  MSAs and reference complexes in the training distribution. Ours has none of
  those properties.

### What we think transfers

1. **Report an interface-restricted metric, or report the raw contact count.**
   ipTM has no zero. A prediction with no inter-chain contacts still receives a
   number in the middle of the range, and that number is reproducible. ipSAE, or
   simply the count of inter-chain residue pairs under a PAE cutoff, makes the
   empty case visibly empty. This single check would have stopped three of our
   four false starts the day they occurred.
2. **Length-match before comparing absolute scores.** ipTM falls with chain
   length (r = −0.536 on log length here). Any ranked list across a
   length-heterogeneous proteome is partly a length ranking. We made this error
   in both directions before noticing.
3. **Replication is necessary and not close to sufficient.** Our most
   reproducible result (r = +0.800 between replicates, rank 1 of 33, z = +2.56)
   was the emptiest. Seeds vary the sampling; they do not vary the systematic
   placement of two chains that do not touch.
4. **Construct boundaries are interfaces.** Free termini dock. Trimming a sticky
   terminus creates a new one that behaves the same way (26% → 80% contact
   frequency for the same ten residues).
5. **Read the source paper for your positive control, not your notes about it.**
6. **Set `--max_parallel_samples`.** The default batches every diffusion sample
   at once; memory scales as samples × length², and the resulting failures
   silently delete your longest cases.

### What would be needed to make this work

- **Paired or virus–host-aware MSAs.** The present setup gives the model no
  coevolutionary information across the interface. With 28 viral sequences there
  may be none to give.
- **An interface-restricted score as the primary ranking statistic**, with a
  pre-declared minimum contact count below which a pair is called empty rather
  than low-scoring.
- **A benchmark with more than one true positive.** A panel with a single
  `direct` partner cannot distinguish "the method fails" from "this pair is
  hard". Ours could not, and that is a design weakness we would fix before any
  repeat.

## Data and code

This report and everything behind it are archived at
[doi:10.5281/zenodo.24792317](https://doi.org/10.5281/zenodo.24792317),
released under CC BY 4.0. That DOI points at this version;
[doi:10.5281/zenodo.24792316](https://doi.org/10.5281/zenodo.24792316)
always resolves to the latest one. The deposit contains the report as a PDF, the vector
source of Figure 1, three derived data tables covering all 48 partners, the
unaggregated per-run result tables, and the ipSAE implementation together with
the scripts that build each table and the figure.

| File | Contents |
| --- | --- |
| `data/table_s1_main_benchmark_per_pair.csv` | 48 partners against the wild-type SARS-CoV-2 bait: ipTM (mean and sd over 3 runs), ipSAE, minimum inter-chain PAE, contact counts, and the fraction of inter-chain residue pairs below 10 Å |
| `data/table_s2_cov2_vs_cov1.csv` | The same 48 partners against both baits in two replicates, with per-replicate and mean deltas; `complete_both_runs = 0` marks the 15 partners lost to out-of-memory failures |
| `data/table_s3_constructs_B_C.csv` | ipTM for the trimmed constructs B and C, two replicates each |
| `data/raw/` | The 13 unaggregated per-run tables and the two pair manifests, one row per prediction |
| `code/` | `ipsae_boltz.py` and the three export scripts |

The predictions themselves are 1,388 completed Boltz-2 pair runs across 21
independent GPU jobs, covering four bait constructs and 48 human partners, on
Baylor University's Kodiak cluster. The full structure and PAE outputs run to
several hundred gigabytes and are not deposited; they are available on request.

## References

1. Miao G, et al. ORF3a of the COVID-19 virus SARS-CoV-2 blocks HOPS
   complex-mediated assembly of the SNARE complex required for autolysosome
   formation. *Dev Cell* 2021;56:427–442.e5.
   [doi:10.1016/j.devcel.2020.12.010](https://doi.org/10.1016/j.devcel.2020.12.010)
2. Walia K, et al. SARS-CoV-2 virulence factor ORF3a blocks lysosome function by
   modulating TBC1D5-dependent Rab7 GTPase cycle. *Nat Commun* 2024;15:2053.
   [doi:10.1038/s41467-024-46417-2](https://doi.org/10.1038/s41467-024-46417-2)
3. Hartmann S, et al. SARS-CoV-2 ORF3a drives dynamic dense body formation for
   optimal viral infectivity. *Nat Commun* 2025;16:4393.
   [doi:10.1038/s41467-025-59475-x](https://doi.org/10.1038/s41467-025-59475-x)
4. Dunbrack RL. ipSAE: an interface-restricted score for predicted
   protein–protein interfaces. 2025. Reference implementation `ipsae.py` v4.
5. Wohlwend J, et al. Boltz-2. Software v2.2.1.
