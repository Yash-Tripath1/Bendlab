# Release readiness and Zenodo versioning

## Decision

GitHub and Zenodo currently report the v2.0.0 release as published. Their
public APIs report 2026-12-07 as the release/publication date; this is later
than the audit date, 2026-11-11, so the timestamp needs reconciliation before
being treated as a past event. The GitHub release and Zenodo record are listed
below as the APIs report them. PR #17 merged into `main` at
`65a2eb8c91b462c37f51ae3fc12c6e821c1deae9`; the `v2.0.0` tag points to that
commit. Zenodo record 24917472 has version DOI `10.5281/zenodo.24917472` under
concept DOI `10.5281/zenodo.23457744`. This document preserves the pre-release
checks and records the reported publication metadata. The v1.0.0 tag and
record remain unchanged. For later releases, start from a fresh, clean clone
of the then-current `origin/main` and adapt the procedure below.

This document is an operational release note, not a scientific-results report.
The Phase E report received a descriptive correction to distinguish the saved
harness tolerance from the preregistered threshold; historical Markdown received
punctuation-only normalization. No scientific result values changed, no fits,
figures, or data were regenerated, and no preregistrations were edited.

## Existing BendLab Zenodo release

The public v1.0.0 landing page was read-only inspected. The licence value in
the table was supplied in the release handoff; it was not established by that
landing page. No Zenodo edits were made.

| Field | Existing release |
|---|---|
| Version | `v1.0.0` |
| Version record | [Zenodo record 23457746](https://zenodo.org/records/23457746) |
| Version DOI | `10.5281/zenodo.23457746` |
| Concept DOI | `10.5281/zenodo.23457744` |
| Resource type | Software |
| Published | 2026-10-18 |
| Creators | Anadi Tripathi; Umaid Siddiqui |
| Archived Git commit | `b09ea5aa6003082b41d726b2b8499ded313dcb21` (`b09ea5a`) |
| Zenodo licence | CC-BY-4.0 |

The v1.0.0 archive predates Phases B0 through E and does not contain the
paper-facing analyses. Preserve that version and its record. The v2.0.0 record
is listed as a new version under the same concept DOI; keep the external
trajectory dataset's attribution to Zenodo record 21206480 separate and
unchanged.

## Published BendLab v2.0.0 release

| Field | v2.0.0 release |
|---|---|
| Version record | [Zenodo record 24917472](https://zenodo.org/records/24917472) |
| Version DOI | [10.5281/zenodo.24917472](https://doi.org/10.5281/zenodo.24917472) |
| Concept DOI | [10.5281/zenodo.23457744](https://doi.org/10.5281/zenodo.23457744) |
| Title | BendLab: reproducible software and analyses of sunflower phototropism |
| Version / resource type | `v2.0.0` / Software |
| Record-reported publication date | 2026-12-07 |
| Creators | Anadi Tripathi (ORCID `0009-0002-9827-698X`); Umaid Siddiqui |
| GitHub release target | `65a2eb8c91b462c37f51ae3fc12c6e821c1deae9` |
| Zenodo record licence | CC-BY-4.0 |
| Archive file | `Yash-Tripath1/Bendlab-v2.0.0.zip` (20,453,149 bytes) |
| Archive MD5 | `0b6cd8fa2c66f392d1759a6d228eeafd` |

The published archive contains both `results/adaptation_inverse_dataset.csv`
and `results/adaptation_instruction_dataset.csv`. The record metadata, title,
version, creator ORCID, licence, parent concept, and file listing were checked
against the public Zenodo record and API.

## Licence scope decision for v2.0.0

The v1.0.0 Zenodo record and repository `LICENSE` remain unchanged. The
published v2.0.0 record declares CC-BY-4.0, verified against the public Zenodo
API; the software code remains MIT-licensed under the repository's top-level
[`LICENSE`](../LICENSE) and `CITATION.cff`. These declarations have different
scopes. The record-level licence does not replace source terms for included
data. Retain component-level attribution and licensing, and do not infer
regeneration or provenance beyond what is documented.

`results/adaptation_inverse_dataset.csv` has a tracked consumer
(`train_inverse_model.py`) but no tracked generator, so its described seed
cannot be independently verified. `results/adaptation_instruction_dataset.csv`
has neither a generator nor a consumer in the current tree. Both gaps and the
SHA-256 values are documented in [`DATA_CONTRACT.md`](../docs/DATA_CONTRACT.md).
These files are included in the published archive as a known reproducibility
limitation, not an open discrepancy. No scientific claim in this release
depends on either file; their inclusion does not imply that they can be
regenerated.

## Repository state and chronology

Before PR #17 merged, read-only GitHub checks found `origin/main` at
`8a0db157f71c9e202ea3e2e067c7c045fca14a9f` (`8a0db15`), with `v1.0.0` as
the only tag and GitHub release. PR #17 then merged; GitHub reports that the
v2.0.0 release and tag point to `65a2eb8c91b462c37f51ae3fc12c6e821c1deae9`.
Zenodo's API reports record 24917472 as published under concept 23457744. For
later releases, recheck the live main SHA, tags, releases, and Zenodo
integration at execution time, then use a fresh clean clone of the then-current
`origin/main`.

`CITATION.cff` records the v2.0.0 version DOI and the publication date reported
by Zenodo, while retaining the MIT code licence and concept DOI. Root
`.zenodo.json` supplies the archive title, version, creator metadata, and
CC-BY-4.0 record licence. Zenodo's metadata was checked against those values.
The v1.0.0 record and repository `LICENSE` remain unchanged.

## Checks run for this metadata reconciliation (2026-11-11)

- `.venv/bin/python -m pytest -q`: 17 passed.
- `.venv/bin/cffconvert --validate --infile CITATION.cff`: valid CFF 1.2.0.
- `.zenodo.json` parsed as JSON; title, version, licence, and creator ORCID
  assertions passed.
- `.venv/bin/python -m pip check`: no broken requirements reported.
- `.venv/bin/python build_site.py`: all four pages generated successfully.
- SHA-256 manifests: 58/58 entries pass in `growth_phase` and 8/8 in
  `07_evidence_pack`.
- Static syntax check: 79 Python files parsed with no syntax errors.
- `git diff --check`, whitespace, and local Markdown-link checks passed.

The Phase C M0 versus B0 W1 RMSE contexts are reconciled in
[`PAPER_DATA.md`](PAPER_DATA.md); neither source report was edited. The
evidence-pack README, reproducibility table, paper outline, and checksum
manifest consistently account for six figures. Figure 6 is a paired
comparison described as parity, not superiority or a formal equivalence test.
The PNG was not regenerated in this audit.

The `growth_phase/README.md` still contains historical branch-handoff language.
It is part of the protected growth-phase package and was not changed. Read it
as the package's original handoff note, not as the current repository release
status.

## v2.0.0 release execution record

The excerpts below preserve the v2.0.0 preflight checks and commands for audit;
they are historical, not instructions to execute now. GitHub and Zenodo report
the v2.0.0 release/record as published, although their reported date is future
to this audit (see the note in the decision section). Do not rerun the release
command or move the tag. For a later version, prepare a new version-specific
checklist from a fresh clean clone of `main`; do not reuse the v2.0.0 constants
unchanged. Keep the documented provenance limitations with both adaptation
CSVs, without implying that they can be regenerated.

### 1. Release checkout and preflight checks (completed)

```powershell
git clone https://github.com/Yash-Tripath1/Bendlab.git
Set-Location Bendlab
git fetch origin --tags
$target = (git rev-parse origin/main).Trim()
if ($LASTEXITCODE -ne 0) { throw "Could not resolve origin/main." }
$status = git status --porcelain
if ($status) { $status; throw "Release checkout is not clean." }
if ($target -ne (git rev-parse HEAD).Trim()) { throw "Checkout is not at origin/main." }
git cat-file -e "${target}:07_evidence_pack/PAPER_DATA.md"
if ($LASTEXITCODE -ne 0) { throw "Paper data sheet is missing from release target." }
git cat-file -e "${target}:07_evidence_pack/figures/fig06_phase_e_equivalence.png"
if ($LASTEXITCODE -ne 0) { throw "Figure 6 is missing from release target." }
git cat-file -e "${target}:.zenodo.json"
if ($LASTEXITCODE -ne 0) { throw ".zenodo.json is missing from release target." }
git cat-file -e "${target}:CITATION.cff"
if ($LASTEXITCODE -ne 0) { throw "CITATION.cff is missing from release target." }
$v1Tag = git ls-remote origin "refs/tags/v1.0.0"
if (-not $v1Tag) { throw "The existing v1.0.0 tag was not found; stop and inspect tags." }
$v1Commit = (git rev-parse "v1.0.0^{commit}").Trim()
if ($v1Commit -ne "b09ea5aa6003082b41d726b2b8499ded313dcb21") {
    throw "The v1.0.0 tag does not resolve to the archived commit recorded for Zenodo."
}
gh release view v1.0.0
if ($LASTEXITCODE -ne 0) { throw "The existing v1.0.0 GitHub release is not visible." }
$existingTag = git ls-remote origin "refs/tags/v2.0.0"
if ($existingTag) { throw "Remote v2.0.0 already exists; inspect it before proceeding." }
gh release list --limit 20
```

The pre-release checks were run from that clean clone:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe build_site.py
```

`07_evidence_pack/SHA256SUMS.txt` is hand-maintained. Regenerate it whenever a
listed artifact is changed or regenerated, and include the updated manifest in
the same commit. `Test-Sha256Manifest` below will hard-fail if the manifest is
not regenerated correctly by throwing on any checksum mismatch.

Both SHA-256 manifests were verified with this PowerShell helper:

```powershell
function Test-Sha256Manifest([string]$Manifest) {
    $directory = Split-Path -Parent $Manifest
    $lines = Get-Content -LiteralPath $Manifest
    foreach ($line in $lines) {
        $parts = $line -split '\s{2,}', 2
        if ($parts.Count -ne 2) { throw "Malformed entry in ${Manifest}: $line" }
        $expected = $parts[0].ToLowerInvariant()
        $path = Join-Path $directory $parts[1]
        $actual = (Get-FileHash -LiteralPath $path -Algorithm SHA256).Hash.ToLowerInvariant()
        if ($actual -ne $expected) { throw "Checksum mismatch: $path" }
    }
    "PASS: $($lines.Count) entries in $Manifest"
}
Test-Sha256Manifest "growth_phase\SHA256SUMS.txt"
Test-Sha256Manifest "07_evidence_pack\SHA256SUMS.txt"
```

The preflight confirmed the existing v1.0.0 release was intact and the
v2.0.0 tag was unused at that point; v1.0.0 was not moved or replaced.

### 2. Verify the existing Zenodo concept (completed)

Before publication, the Zenodo GitHub integration was synced and
`Yash-Tripath1/Bendlab` was confirmed against the existing BendLab concept DOI
`10.5281/zenodo.23457744`. The v2.0.0 release was processed as a version of
that concept, not as a separate concept record. The merged release target
contained both root metadata files: `.zenodo.json` supplied the archive title,
version, creator data, and CC-BY-4.0 record licence; `CITATION.cff` supplied
the software citation and MIT code licence. The published Zenodo metadata was
subsequently checked against those values.

### 3. GitHub release creation (completed)

The following command was used from the clean release clone. `--target` pinned
the release tag to the verified merged `main` commit. The release and tag were
then verified against `$target`. Do not run this command again.

```powershell
gh release create v2.0.0 `
  --target $target `
  --title "BendLab v2.0.0" `
  --notes "Paper-facing evidence release. Includes the reviewed Phase B0 through Phase E analyses and the six-figure evidence pack. See 07_evidence_pack/RELEASE_READINESS.md for scope and limitations."
if ($LASTEXITCODE -ne 0) { throw "GitHub release creation failed." }
```

The GitHub release and tag were verified against the intended commit with:

```powershell
gh release view v2.0.0
if ($LASTEXITCODE -ne 0) { throw "GitHub release v2.0.0 is not visible." }
git fetch origin --tags
$tagCommit = (git rev-parse "v2.0.0^{commit}").Trim()
if ($tagCommit -ne $target) { throw "v2.0.0 does not point to the verified release commit." }
```

### 4. Zenodo record checks (completed)

Zenodo's public landing page and read-only API report the v2.0.0 record as
published. The following metadata were checked against the record:

1. v1.0.0 remains record 23457746; its tag and GitHub release were not changed.
2. v2.0.0 is record 24917472 under concept DOI `10.5281/zenodo.23457744`.
3. The title is `BendLab: reproducible software and analyses of sunflower
   phototropism`; version is `v2.0.0`; resource type is Software; creators are
   Anadi Tripathi (ORCID `0009-0002-9827-698X`) and Umaid Siddiqui.
4. Zenodo reports record-level licence CC-BY-4.0. The repository code licence
   remains MIT. Both legacy adaptation CSVs are present in the 20,453,149-byte
   archive; their known reproducibility limitations are documented above and
   in [`DATA_CONTRACT.md`](../docs/DATA_CONTRACT.md).
5. The version DOI is `10.5281/zenodo.24917472`; the archive is
   `Yash-Tripath1/Bendlab-v2.0.0.zip` with MD5
   `0b6cd8fa2c66f392d1759a6d228eeafd`. The concept DOI continues to identify
   the version group.

The citation update records the version DOI in `CITATION.cff` and
`README.md`; `CITATION.cff` also carries the publication date reported by
Zenodo. Do not move or recreate the v2.0.0 tag.
