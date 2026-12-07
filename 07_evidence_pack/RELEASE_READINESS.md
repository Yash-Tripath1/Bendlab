# Release readiness and Zenodo versioning

## Decision

The v2.0.0 release procedure is documented for the human release operator; no
v2.0.0 tag, GitHub release, or Zenodo version was created as part of this work.
On 2026-12-07, read-only checks found `origin/main` at
`8a0db157f71c9e202ea3e2e067c7c045fca14a9f` (PR #16 merge), the existing
`v1.0.0` tag at `b09ea5aa6003082b41d726b2b8499ded313dcb21`, and only the
`v1.0.0` GitHub release. Recheck these remote facts when operating the release.
The active-session worktree is not the release target: it is based on `4f33ede`
and contains unmerged and untracked changes. Review and merge the proposed
metadata/documentation changes through a PR first; then use a fresh clone of the
latest `origin/main` and follow the Windows PowerShell procedure below. Complete
the data-provenance review as well as the metadata checks before creating the
GitHub release and linking Zenodo.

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

The v1.0.0 archive predates Phases B0 through E and therefore does not contain
the analyses intended for the paper. Preserve that version. The paper-facing
release should be v2.0.0 as a new version under concept DOI
`10.5281/zenodo.23457744`, not as a separate Zenodo concept record. Zenodo
will assign a new version-specific DOI for v2.0.0; record that DOI after the
archive is created. Keep the external trajectory dataset's source attribution
to Zenodo record 21206480 separate and unchanged.

## Licence scope decision for v2.0.0

The v1.0.0 Zenodo record and repository `LICENSE` remain unchanged. For the
planned v2.0.0 Zenodo record, the selected record-level licence is CC-BY-4.0;
the software code remains MIT-licensed under the repository's top-level
[`LICENSE`](../LICENSE). These declarations have different scopes. The
record-level choice does not replace source terms for included data. Retain
component-level attribution and licensing, and verify the redistribution
rights and provenance of every included item. The v2.0.0 `CITATION.cff`
therefore identifies the software licence as MIT; set the Zenodo record-level
licence separately to CC-BY-4.0. Do not change the v1.0.0 record or the
repository `LICENSE`.

The current [`DATA_CONTRACT.md`](../docs/DATA_CONTRACT.md) documents
`results/adaptation_instruction_dataset.csv` as having no tracked generator,
source record, or current consumer. The inverse dataset is consumed by
`train_inverse_model.py`, but its generator is not present and the described
seed cannot be independently verified from this checkout. A separate v2
handoff claims a tracked generator; a search of the current workspace did not
corroborate that claim. Reconcile this provenance discrepancy against the
actual release commit before packaging. Decide whether the 20,000-row training
artifacts belong in the paper-facing archive; do not describe them as
third-party data or claim exact regeneration until the source is established.
The files remain in the tree. **Release gate:** do not create the v2.0.0 tag
until the provenance discrepancy and the archive scope of these artifacts have
been resolved in the reviewed release commit.

## Repository state and chronology

On 2026-12-07, read-only GitHub checks found `origin/main` at
`8a0db157f71c9e202ea3e2e067c7c045fca14a9f` (`8a0db15`), the PR #16 merge,
with `v1.0.0` as the only tag and GitHub release. The current active-session
branch remains based on `4f33ede`; its dirty worktree is not a release target.
No v2.0.0 tag, GitHub release, or Zenodo publication has been made. Recheck the
live main SHA, tags, and releases at execution time; after this metadata change
is reviewed and merged via PR, use a fresh clean clone of the then-current
`origin/main` and run the documented checks.

The proposed `CITATION.cff` prepares v2.0.0 with the selected stable title,
MIT code licence, and Anadi Tripathi's verified ORCID. It omits a release date
and version-specific DOI until those exist; the concept DOI is retained. The
root `.zenodo.json` specifies the matching archive title, version, creator
metadata, and record-level CC-BY-4.0 licence. Validate both files locally and
confirm the GitHub-Zenodo integration is enabled for the existing concept
before creating the release. The `.zenodo.json` must be present in the merged
release commit; after the release is processed, verify the actual Zenodo record
metadata. Do not change the v1.0.0 record.

## Readiness checks completed

- On 2026-12-07, `.venv/bin/python -m pytest -q`: 17 passed in 1.47s.
- On 2026-12-07, `.venv/bin/cffconvert --validate --infile CITATION.cff`:
  valid CFF 1.2.0 metadata for the proposed v2.0.0 citation.
- On 2026-12-07, `.zenodo.json` parsed as JSON; checks confirmed the selected
  title, `v2.0.0` version, Software upload type, `cc-by-4.0` record licence,
  and Anadi Tripathi's ORCID. This is a local content check, not a validation
  by Zenodo's importer.
- A GitHub Actions workflow is added to run the regression suite on pushes,
  pull requests, and manual dispatch with Python 3.11 and `requirements.txt`.
  Verify its first GitHub check is green after this audit update is merged; no
  CI result is claimed here.
- `python build_site.py`: all four pages generated successfully.
- `growth_phase/SHA256SUMS.txt`: 58 of 58 entries pass.
- `07_evidence_pack/SHA256SUMS.txt`: 8 of 8 entries pass, including Figure 6.
- Static syntax check: 79 Python files parsed, no syntax errors.
- On 2026-12-07, `.venv/bin/python -m pip check`: no broken requirements reported.
- The Phase C M0 versus B0 W1 RMSE contexts are reconciled in
  [`PAPER_DATA.md`](PAPER_DATA.md); neither source report was edited.
- The evidence-pack README, reproducibility table, paper outline, and checksum
  manifest now consistently account for six figures. Figure 6 is a paired
  comparison described as parity, not superiority or a formal equivalence
  test. The PNG was not regenerated in this audit.

The `growth_phase/README.md` still contains historical branch-handoff language.
It is part of the protected growth-phase package and was not changed. Read it
as the package's original handoff note, not as the current repository release
status.

## Human procedure for GitHub release v2.0.0 and Zenodo versioning

Run these steps yourself in Windows PowerShell only after the chronology,
provenance, and release-metadata reviews above are resolved. This procedure is
for a clean clone; do not run it from the current active-session checkout.

### 1. Prepare and verify the release commit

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

Run the project checks from that clean clone before releasing:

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

Verify both SHA-256 manifests in PowerShell:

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

Confirm the existing v1.0.0 release is intact and the version-specific tag name
is unused. Do not move or replace v1.0.0.

### 2. Connect the existing Zenodo concept before publishing

In the Zenodo GitHub integration settings, run **Sync now** and confirm
`Yash-Tripath1/Bendlab` is enabled and associated with the existing BendLab
concept DOI `10.5281/zenodo.23457744`. Confirm that a new GitHub release will
create a version of that concept, not a separate concept record. The merged
release target must contain both root metadata files: `.zenodo.json` supplies
the intended Zenodo record title, version, creator data, and CC-BY-4.0 record
licence; `CITATION.cff` supplies the software citation and MIT code licence.
Check any available Zenodo draft/import preview against those choices. If the
integration publishes immediately, make sure the metadata commit is merged
before creating the GitHub release, then verify the record as soon as it
appears. Do not manually create a separate Zenodo concept record for v2.0.0.

### 3. Create the GitHub release

After the clean target and checks are verified, create the GitHub release from
PowerShell. `--target` pins the release tag to the previously verified commit.
This command creates the tag and release; it is intentionally included for the
human operator and was not run during this audit.

```powershell
gh release create v2.0.0 `
  --target $target `
  --title "BendLab v2.0.0" `
  --notes "Paper-facing evidence release. Includes the reviewed Phase B0 through Phase E analyses and the six-figure evidence pack. See 07_evidence_pack/RELEASE_READINESS.md for scope and limitations."
if ($LASTEXITCODE -ne 0) { throw "GitHub release creation failed." }
```

Verify the GitHub release and that its tag resolves to the intended commit:

```powershell
gh release view v2.0.0
if ($LASTEXITCODE -ne 0) { throw "GitHub release v2.0.0 is not visible." }
git fetch origin --tags
$tagCommit = (git rev-parse "v2.0.0^{commit}").Trim()
if ($tagCommit -ne $target) { throw "v2.0.0 does not point to the verified release commit." }
```

### 4. Verify the Zenodo version and DOI

After Zenodo processes the GitHub release, inspect the Zenodo record pages
manually:

1. Confirm the existing v1.0.0 record remains record 23457746 and its files are
   unchanged.
2. Confirm a v2.0.0 record appears under concept DOI
   `10.5281/zenodo.23457744`, rather than as a separate concept record.
3. Before publication, set and verify the exact archive title
   `BendLab: reproducible software and analyses of sunflower phototropism`;
   this is the selected stable title for v2.0.0 and future versions. Do not
   publish with the owner/repository slug or a version number in the title,
   because the title should identify the software series. Do not alter the
   existing v1.0.0 metadata. Confirm
   the separate version field is `v2.0.0`, resource type Software, and creators
   are Anadi Tripathi (ORCID `0009-0002-9827-698X`) and Umaid Siddiqui. Set the
   Zenodo record-level licence to CC-BY-4.0. The code remains MIT under the
   repository `LICENSE`, and bundled source data retain their own terms. Do not
   change the v1.0.0 record or the code licence.
4. Copy the new version-specific DOI from the v2.0.0 landing page. Verify that
   it resolves to the new record and that the concept DOI still resolves to
   the version group. Use the version-specific DOI in the paper's software
   citation; retain the concept DOI when citing the series of versions.
5. Record the new DOI, GitHub tag, exact commit SHA, Zenodo version, licence
   metadata, and archive checksum in the paper and release notes. After Zenodo
   confirms the version-specific DOI, make a separate reviewed metadata PR to
   add that DOI (and the new record URL/release date) to `CITATION.cff` and
   `README.md`; do not move or recreate the v2.0.0 tag for that follow-up.

Do not report v2.0.0 as archived until these checks are complete. The v1.0.0
landing page was read-only inspected, but the record-level licence in the table
was supplied in the release handoff; verify the displayed metadata during the
human release procedure.
