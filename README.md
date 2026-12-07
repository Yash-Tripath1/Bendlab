# BendLab

**Project status:** Computational analyses are documented; wet-lab validation remains open
([Current Status](docs/CURRENT_STATUS.md)). Cite the software with [CITATION.cff](CITATION.cff);
see the [Zenodo archive section](#citation-and-software-archive) for archive details.

[Choose a task-based reading path](docs/READING_PATH.md)

**Parameter identifiability in a minimal model of phototropic stem bending**

BendLab asks what stem-angle trajectories can reveal about a plant's internal parameters. It combines a four-parameter simulator, fits to published sunflower trajectories, external benchmarking, shape-extension audits, and growth-aware analyses.

## Read the paper

<a href="https://yash-tripath1.github.io/Bendlab/research-paper.html"><img src="docs/papers/paper-cover.jpg" alt="Cover page of the BendLab research paper" width="220"></a>

**[Read the full paper online](https://yash-tripath1.github.io/Bendlab/research-paper.html)** · [Download the 27-page PDF](docs/papers/BENDLAB_Research.pdf) · [Zenodo archive](https://doi.org/10.5281/zenodo.24917472)

The online reader keeps the original figures and equations intact, provides section shortcuts, and embeds the PDF for browser search and zoom.

## Start here

| Destination | Use |
|---|---|
| [Short project summary](bendlab_about.html) | Concise explanation of the research question, evidence, and limits |
| [Current status](docs/CURRENT_STATUS.md) | Canonical cross-workstream findings, withdrawals, and open questions |
| [Problem statement](PROBLEM_STATEMENT.md) | Model definition, research question, and H1-H8 criteria |
| [Paper data sheet](07_evidence_pack/PAPER_DATA.md) | Source-linked paper numbers, definitions, and qualifications |
| [Research map](docs/RESEARCH_MAP.md) | Evidence, code, data, and extension routes |
| [Reading paths](docs/READING_PATH.md) | Task-based routes for orientation, checking a number, reproduction, and extension |
| [Quickstart](docs/QUICKSTART.md) | Environment setup, regression tests, and verified artifact checks |

## Research at a glance

The canonical model tracks stem angle and bend rate under light direction. Its four fitted settings are response gain, sensing lag, maximum bend-rate parameter, and effective light angle. It is a phenomenological model, not a physiological growth model. See [`PROBLEM_STATEMENT.md`](PROBLEM_STATEMENT.md) and [`sim.py`](sim.py).

Experiment Series 1 finds that similar trajectories can arise from different parameter combinations; the saved Fig1C analysis flags the maximum-rate parameter as locally unidentifiable in 47 of 48 fits. The external benchmark reports W1 median held-out RMSE of 14.41 degrees versus 9.73 degrees for the B1 group-mean baseline (unrounded B1 median: 9.7347 degrees). Phase E's preregistered W3 threshold was not met: its median held-out RMSE was 9.9968 degrees against a strict-below-9.73-degree criterion. These are results for stated data and model classes, not biological mechanisms.

Growth-aware Phases A to E report an early-length association, no improvement from the tested length-aware models over M0 in held-out prediction, a design simulation, and a negative Phase E primary threshold result. No wet-lab validation or biological mechanism is established. The Phase C and external benchmark RMSE values use different samples and model/evaluation contexts; see the discrepancy note in [`PAPER_DATA.md`](07_evidence_pack/PAPER_DATA.md).

## Evidence and code

- [`docs/INDEX.md`](docs/INDEX.md) indexes project documents and user-facing pages.
- [`docs/DATA_CONTRACT.md`](docs/DATA_CONTRACT.md) records data handling, provenance, and the inverse-model dataset hashes.
- [`07_evidence_pack/REPRODUCIBILITY.md`](07_evidence_pack/REPRODUCIBILITY.md) documents the evidence-pack commands and outputs.
- Directories 03 and 04 are archived sub-projects retained as evidence, not paper claims. Their scopes and limits are described in the [Research Map](docs/RESEARCH_MAP.md).

Code is released under the MIT license. The measured PLOS data and external archive retain their source licenses and attribution; see [`LICENSE`](LICENSE), [`docs/DATA_CONTRACT.md`](docs/DATA_CONTRACT.md), and [`docs/DATA_SOURCES.md`](docs/DATA_SOURCES.md).

For preserved long-form context and archived records, see the
[Project Overview](docs/PROJECT_OVERVIEW.md) and [Documentation Index](docs/INDEX.md).

## Citation and software archive

The archived BendLab software release **v1.0.0** is available from Zenodo at
[10.5281/zenodo.23457746](https://doi.org/10.5281/zenodo.23457746). It was
archived from commit `b09ea5a` and predates Phases B0 through E, so this
version DOI does not identify the current paper-facing code. The series is
linked by concept DOI
[10.5281/zenodo.23457744](https://doi.org/10.5281/zenodo.23457744). Zenodo
lists the paper-facing **v2.0.0** release under that concept DOI. Cite the
version with DOI
[10.5281/zenodo.24917472](https://doi.org/10.5281/zenodo.24917472); use the
concept DOI when citing the version series. `CITATION.cff` records the v2.0.0
version DOI. The Zenodo record-level licence is CC-BY-4.0, while the software
code remains MIT-licensed. The frozen v2.0.0 ZIP retains a pre-publication
`CITATION.cff` with no DOI field; the repository copy is updated, but the ZIP
cannot be changed in place. A separately versioned follow-up release is
required to distribute an archive with updated citation metadata. Both legacy
adaptation CSVs remain in the archive; their provenance limitations and
SHA-256 values are documented in [`docs/DATA_CONTRACT.md`](docs/DATA_CONTRACT.md).
This is the BendLab software record, not the separate external trajectory
dataset record 21206480 (see [`docs/DATA_SOURCES.md`](docs/DATA_SOURCES.md)).
