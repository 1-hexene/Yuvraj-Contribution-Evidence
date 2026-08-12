# Yuvraj Contribution Evidence Package

## Key Findings

This package reviews Yuvraj Chhabra's Git-visible contribution to the audited `main` repository snapshot.

### 1. 47 raw commits represent 34 unique logical patches

The audited history contains **47 Yuvraj-authored non-merge commits**.

Stable patch analysis identified:

- **34 unique logical patches**
- **13 exact duplicate patch groups**
- **26 of the 47 raw commits** belong to those duplicate groups
- After counting each equivalent patch once, 13 redundant commit entries are removed, reducing 47 raw commits to 34 unique stable patches.

Raw line changes:

- 5,844 additions
- 956 deletions

After exact patch deduplication:

- **4,615 additions**
- **945 deletions**

Raw commit count therefore should not be treated as the number of distinct implemented changes.

### 2. Most deduplicated additions were concentrated outside independent core-feature implementation

Of the 4,615 deduplicated additions:

| Category | Unique patches | Additions | Deletions | Share of additions |
|---|---:|---:|---:|---:|
| Documentation / OpenAPI | 13 | 1,130 | 12 | 24.5% |
| Testing / CI | 6 | 805 | 60 | 17.4% |
| Polish / refactor | 9 | 803 | 742 | 17.4% |
| Frontend feature / UI development | 4 | 768 | 78 | 16.6% |
| Core feature / feature extension | 2 | 1,109 | 53 | 24.0% |
| **Total** | **34** | **4,615** | **945** | **100%** |

Documentation/OpenAPI + Testing/CI + Polish/refactor account for:

**2,738 / 4,615 = 59.3%**

If frontend feature/UI development is also included, these categories account for:

**3,506 / 4,615 = 76.0%**

These are legitimate engineering contributions, but they should not be treated as equivalent to independent implementation of new core product functionality.

### 3. Contribution activity is highly concentrated in a short period

Across the 34 unique logical patches:

- **27 of 34 (79.4%)** have an author date of **4 August 2026**
- **29 of 34 (85.3%)** have author dates between **3 and 5 August 2026**
- Only **4 of 34** have author dates in July

A block of 29 unique commits also has a committer date of 5 August 2026, with many sharing the same committer timestamp.

Git author and committer timestamps are reported descriptively only. They are not used by themselves to infer when the underlying work was performed.

### 4. Several feature-labelled contributions extend functionality that already existed in the repository

The clearest example is:

**7b9d54f — "Add firmware version lifecycle management (W15CDONUT-19)."**

Relevant earlier implementation includes:

- **f8305b22 — Qiushi Liang — 2026-07-11**
  - firmware publishing
  - `status = "published"`
  - `published_at`
  - `is_current`
  - clearing the previous current version
  - firmware unpublishing back to draft

- **a73da999 — Qiushi Liang — 2026-07-13**
  - `/api/firmware/update-manifest`
  - selection of the published current firmware
  - return of version, checksum, `published_at`, and download information

The later `7b9d54f` commit substantially extended this existing lifecycle implementation rather than creating firmware lifecycle management from scratch.

Two additional provenance cases were identified:

- **d1eb224 — flaw mapping**
  - Earlier commit **27b327fd — Wen Ma — 2026-07-15** documented that the Admin UI already collected ETSI/MITRE tags, the `FlawMapping` model and firmware relationship already existed, and the missing work was the backend/API creation and linking layer.
  - `d1eb224` contains substantial new backend implementation, but it completed an already designed and partially implemented feature foundation.

- **4813062 — dashboard verifier logic**
  - `Dashboard.jsx` already existed and, immediately before this commit, its parent-state line provenance was Wen Ma 296 lines, Qiushi Liang 86 lines, and Yuvraj Chhabra 4 lines.
  - Earlier backend commit **a73da999 — Qiushi Liang — 2026-07-13** already implemented the firmware update-manifest capability.
  - `4813062` added genuine new frontend verifier/update-check logic on top of existing frontend and backend infrastructure.

Detailed verification commands and provenance references are provided in:

`03_PROVENANCE/06_existing_feature_provenance_cases.txt`

and:

`03_PROVENANCE/07_provenance_verification_index.txt`

### 5. Yuvraj also made identifiable substantive contributions

The evidence also supports genuine substantive work, including:

- a new flaw-mapping API module and dedicated tests
- substantial sequential Dashboard frontend development
- six new reusable UI components and dark-theme infrastructure
- Playwright / E2E / CI work
- OpenAPI / Swagger documentation tooling

### 6. High proportion of single-file commits and micro-commit slicing

Analysis of commit structure and timestamps reveals strong evidence of commit count inflation:

- **36 of 47 raw commits (76.6%)** and **24 of 34 unique patches (70.6%)** modified only **a single file**.
- **Second-level batching**: Multiple single-file commits were committed seconds apart (e.g. 4 separate commits modifying `Dashboard.jsx` within 30 seconds on 4 August at 19:45; 5 single-file commits setting up Swagger UI within 1 minute at 15:31).
- **Document slicing**: A single file (`backend/openapi/openapi.yaml`) was split into 7 separate logical commits.

While the underlying code modifications represent legitimate work, the systematic slicing of changes into single-file micro-commits created within seconds of each other indicates intentional commit count inflation.

Detailed analysis file:
`04_SUMMARY/11_single_file_commit_slicing_analysis.txt`

## Overall Finding

The repository history supports real and identifiable contributions by Yuvraj.

At the same time, the evidence shows that:

- the raw 47-commit count contains **13 exact duplicate patch groups**
- the 47 raw commits represent **34 unique logical patches**
- **76.6%** of raw commits (36 of 47) modify only a single file, with evidence of second-level micro-commit slicing
- **59.3%** of deduplicated additions are documentation/OpenAPI, testing/CI, or polish/refactor
- **76.0%** fall into those categories plus frontend/UI development
- **79.4%** of unique patches have an author date of 4 August
- **85.3%** have author dates between 3 and 5 August
- several larger feature-labelled contributions extend functionality or feature foundations that were already present in the repository

Contribution should therefore be evaluated by the **nature, originality, provenance, and technical substance of the work**, rather than raw commit count or raw line totals alone.

---

## Audit Basis

Repository:

`unsw-cse-comp99-3900/capstone-project-26t2-9900-w15c-donut`

Audited `main` snapshot:

`e838f1a2d9cce1f461219845041ea31dd57fa5c8`

Contributor identity used for Git history:

- GitHub account: `YUV3571`
- Git author email: `48411485+YUV3571@users.noreply.github.com`

Only commits reachable from the audited `main` snapshot are included.

Merge commits are excluded from line-change totals.

Exact patch equivalence is determined using:

```bash
git patch-id --stable
```

Commits with the same stable patch ID are counted once in deduplicated logical totals.

Category classification is an analytical grouping based on the primary purpose and files changed by each unique patch. Raw commit and patch evidence is preserved separately.

Parent-state `git blame` evidence describes the provenance of code already present before a selected commit. It does not by itself determine authorship of lines newly introduced by that commit.

---

## Evidence Structure

### `00_REPO_STATE`

Repository snapshot and audit baseline.

### `01_RAW_AUDIT`

Raw non-merge commit inventory, numstat output, full diffs, and date data.

### `02_DUPLICATE_ANALYSIS`

Stable patch IDs, exact duplicate patch groups, and deduplicated line-change statistics.

### `03_PROVENANCE`

Selected feature provenance analysis, parent-state ownership/blame evidence, and direct verification commands.

Key files:

- `06_existing_feature_provenance_cases.txt`
- `07_provenance_verification_index.txt`

### `04_SUMMARY`

Unique-patch inventory, classification, category statistics, and timing analysis.

### `05_KEY_CASES`

Focused summaries of technically substantive contribution cases.

---

## Scope and Limitations

This package concerns Git-visible repository provenance only.

It does not attempt to determine:

- contributor intent
- hours worked
- work performed outside Git
- whether a particular Git history pattern resulted from rebase, cherry-pick, recovery, or another workflow unless the repository evidence directly establishes that fact

The purpose is to distinguish raw Git activity from unique logical changes and to make the provenance of selected feature contributions directly verifiable.
