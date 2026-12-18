# [Note on Claude Conjectures #99] Does G-skipping remove the upstream G?

- **Target source** — Anthropic, [*Nascent proteins of some dinoflagellates may influence which guanines are modified in their own mRNAs*](https://conjectures.claude.com/genome-gazing/99), version 1, 17 December 2026.
- **Focus of this report** — The assignment of a one-G deficit to the last base of a codon.

In [*Claude Conjectures*, Genome Gazing #99](https://conjectures.claude.com/genome-gazing/99), Anthropic proposes that a protein being made may influence chemical changes to the RNA that encodes it. [Figure 1a](https://conjectures.claude.com/genome-gazing/99#b-fig) describes some reads as missing the final G of AUG or GUG when another G follows.

**This GitHub repository shows that the reported RNA-seq reads alone cannot distinguish whether the upstream (first) G or the downstream (second) G of `GG` was skipped. Either omission produces the exact same sequence.** The signal can still be associated with a codon boundary even when its exact position remains unresolved.

![Anthropic vs. This GitHub repository — 1st G OR 2nd G gives the same read AUGAC](diagram.svg)

### Contributions

- **Main contribution** — Points out that omitting either the first or second G in `AUG|G` / `GUG|G` produces the exact same RNA-seq read.
- **Secondary contribution ([Appendix C](#appendix-c-dna-sample-labels))** — Notes that a second DNA run in Evidence 1 (`ERR11217401`) has the same `rt-383` / `RCC1521` strain-name mismatch already flagged for `ERR11217402`.

## 1. Background and problem statement

| | Anthropic’s conjecture (#99) | This GitHub repository |
|---|---|---|
| **Which G in `GG`?** | Final G of `AUG` / `GUG` (1st G). | 1st G **or** 2nd G (both give the exact same read). |
| **How to label it** | Reported as the upstream G (Fig. 1a). | Describe as one fewer G across the boundary, or state `G3` as a convention. |

### Background

In standard molecular biology, sequence information flows in one direction—from mRNA to protein—as a ribosome reads mRNA in three-base codons. An RNA-seq read records only the resulting string of bases; codon boundaries (such as the bar in `AUG|GAC`) and the identity of an omitted letter do not appear in the read itself.

In [*Claude Conjectures* #99](https://conjectures.claude.com/genome-gazing/99), Anthropic proposes an intriguing exception in some dinoflagellates: as a soluble protein emerges from the ribosome, its already-synthesized amino acids may influence chemical modifications on its own mRNA. Upstream arginine and aromatic residues tracked higher modification-like signals, whereas acidic residues and glutamine tracked lower signals, and amino acid weights fitted in one species (*Effrenium voratum*) predicted the pattern in another (*Karlodinium ballantinum*, [Figure 2](https://conjectures.claude.com/genome-gazing/99#b-ev-transfer)).

### Anthropic’s conjecture: G-skipping

Anthropic’s signal centers on codon-boundary `GG` motifs—internal `AUG` or `GUG` codons followed immediately by another `G` (`AUG|G` and `GUG|G`, [Figure 1a](https://conjectures.claude.com/genome-gazing/99#b-fig)). At these `GG` junctions, RNA-seq reads occasionally show one fewer `G` (“G-skipping”), as can happen when reverse transcriptase skips a chemically modified guanine.

Three lines of evidence tie these `GG` skips to translated mRNA rather than DNA deletions or random errors: in *E. voratum*, skips are far more frequent in RNA than in DNA (`407` vs `7` per million), strongly concentrated in the translated reading frame (`4,761` vs `23` and `38` per million past codon 400, [Figure 1c](https://conjectures.claude.com/genome-gazing/99#b-fig)), and accompanied by a `1.19–1.41×` excess of read starts `8–20 nt` downstream across eight datasets ([Evidence 1](https://conjectures.claude.com/genome-gazing/99#b-ev-genome)).

A chemical modification of guanine is proposed as one explanation, while the authors also discuss RNA damage, library artifacts and RNA base composition as rival explanations.

### This repository’s observation: either G in GG

In [Figure 1a](https://conjectures.claude.com/genome-gazing/99#b-fig) (and [Evidence 1](https://conjectures.claude.com/genome-gazing/99#b-ev-genome)), Anthropic describes G-skipping at codon-boundary `GG` motifs (`AUG|G` and `GUG|G`) as a loss of the upstream (first) G—the final base of the upstream codon.

However, when two `G`s sit side by side across a codon boundary, an RNA-seq read records only a length difference relative to the reference; omitting either the first G or the second G produces the exact same sequence, so assigning the skip to one specific G requires an extra step (see [Appendix B](#appendix-b-precedent-in-rna-and-indel-analysis) for prior handling in RNA analysis).

## 2. How this observation changes the interpretation

| Aspect | Anthropic’s proposal (#99) | What this repository implies |
|---|---|---|
| **Missing base** (Fig. 1a) | Final G of `AUG` / `GUG` (`G3`). | Either `G3` or `G4` gives the same read (longer flanks and `GGG+` runs keep the tie); state any chosen base as a convention. |
| **Reading frame** (Fig. 1c) | In-frame enrichment (`4,761` vs `23`/`38`). | Identifies the motif’s frame, not `G3` vs `G4`. |
| **Read starts** (Evidence 1) | Excess in `+8 to +20 nt` window. | `G3` (`+8..+20`) and `G4` (`+9..+21`) share 12 of 13 offsets (assuming inclusive endpoints); needs calibrated offset-by-offset check. |

Anthropic proposed that G-skipping removes the upstream G (`G3`) of `AUG|G` and `GUG|G`, whereas this repository shows that the read sequence alone is equally consistent with skipping either `G3` or the downstream G (`G4`).

**What this affects:**
- **Figure 1a (missing base)** — The read alone cannot pinpoint `G3`, so the observation is better described as one fewer G across the `GG` boundary (or with `G3` labelled as a convention).
- **Figure 1c & Evidence 1 (frame and read starts)** — Frame enrichment identifies the motif’s reading frame rather than `G3` vs `G4`, and the `+8 to +20` read-start window shares 12 of 13 offsets between `G3` and `G4` (assuming inclusive endpoints).

## AI disclosure

Kenta Kitamura ([KitaKen1](https://github.com/KitaKen1) on GitHub) prepared this report with assistance from a large language model (LLM).

## Appendix A. Feedback to Anthropic

*Submitted to Anthropic on 19 December 2026 regarding version 1 (17 December 2026).*

> Feedback on Claude Conjectures — Genome Gazing #99
>
> https://conjectures.claude.com/genome-gazing/99
>
> Figure 1a describes the missing base as the final G of AUG or GUG when another G follows.
>
> However, in AUGGAC (and similarly GUGG), there are two possibilities—omitting the last base of AUG or the first base of the next codon—and both produce the exact same read (AUGAC). Frame enrichment in Figure 1c identifies the reading frame of the motif, but does not distinguish these two placements either.
>
> A possible revision would be to describe this as “one fewer G in the run of Gs spanning the codon boundary” and label any chosen position as a convention.
>
> I’ve posted a more detailed explanation in the repository below.
>
> GitHub: https://github.com/KitaKen1/note-claude-conjectures-99-g-skip

## Appendix B. Precedent in RNA and indel analysis

Ambiguous deletions in repeated bases (such as `GG`) are a known coordinate-assignment issue in sequence analysis:

- **[Siegfried et al. (2014), alignment parsing](https://pmc.ncbi.nlm.nih.gov/articles/PMC4259394/)** (*Nature Methods*) — Excluded ambiguously aligned deletions to protect single-base resolution.
- **[ShapeMapper 2](https://github.com/Weeks-UNC/shapemapper2/blob/master/docs/analysis_steps.md#ambiguously-aligned-mutation-handling)** — Places ambiguous deletions at the 5′ end as an explicit convention to retain useful signal.
- **[Assmus et al. (2013)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3642179/)** (*PLOS ONE*) — Documents the same sequence equivalence for genomic indels, despite the different biology.

Both RNA approaches recognize the ambiguity; neither establishes which rule Anthropic used.

## Appendix C. DNA sample labels

Comparing ENA run, BioSample and experiment metadata in [PRJEB61191](https://www.ebi.ac.uk/ena/browser/view/PRJEB61191) shows that the isolate discrepancy noted by Anthropic affects a second DNA run as well. [Shah et al. (2024)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11114475/) treat `rt-383` and `RCC1521` as separate isolates.

| Run | Role | Title / alias / library, normalized | Description |
|---|---|---|---|
| [ERR11217401](https://www.ebi.ac.uk/ena/browser/api/xml/SAMEA112879425) | Deeper DNA comparison | rt-383 | RCC1521 |
| [ERR11217402](https://www.ebi.ac.uk/ena/browser/api/xml/SAMEA112879426) | Title-matched and deeper DNA comparisons | rt-383 | RCC1521 |
| [ERR11217403](https://www.ebi.ac.uk/ena/browser/api/xml/SAMEA112879428), [ERR11217404](https://www.ebi.ac.uk/ena/browser/api/xml/SAMEA112879429) | RNA | rt-383 | rt-383 |
| [ERR11217398](https://www.ebi.ac.uk/ena/browser/api/xml/SAMEA112879416) | Metadata comparison only | RCC1521 | RCC1521 |

Anthropic flags `ERR11217402`; the same discrepancy also affects `ERR11217401`. All three DNA records share identical description text, consistent with reused text. These records cannot establish a sample swap or invalidate the RNA–DNA difference (`407` vs `7` per million). The extra record affects the description of the deeper check, not the inputs to the 407 vs 7 comparison.

## History of this repository

- **19 December 2026** — Published this note on GitHub ([Wayback Machine snapshot of this repository](https://web.archive.org/web/20261218151857/https://github.com/KitaKen1/note-claude-conjectures-99-g-skip)).
- **19 December 2026** — Submitted [feedback](#appendix-a-feedback-to-anthropic) to Anthropic on [Genome Gazing #99](https://conjectures.claude.com/genome-gazing/99) ([Wayback Machine snapshot of the original report](https://web.archive.org/web/20261218152816/https://conjectures.claude.com/genome-gazing/99)).
