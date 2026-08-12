# Git Contribution Audit Report: Yuvraj Chhabra

**Target Repository**: `unsw-cse-comp99-3900/capstone-project-26t2-9900-w15c-donut`  
**Audited Baseline Branch / Commit**: `main` snapshot `e838f1a2d9cce1f461219845041ea31dd57fa5c8`  
**Contributor Identity**: Yuvraj Chhabra (`YUV3571` / `48411485+YUV3571@users.noreply.github.com`)  
**Context**: UNSW CSE COMP9900 Capstone Project (26T2)  

---

## Executive Summary

This package presents an empirical Git history audit of contributor **Yuvraj Chhabra** to evaluate the nature, originality, provenance, and true technical volume of his contributions to the `capstone-project-26t2-9900-w15c-donut` repository.

While Git history shows **47 raw commits** authored by Yuvraj, rigorous patch deduplication, parent-state line blame, timestamp analysis, and scope classification reveal that **raw commit counts and raw line totals significantly misrepresent the actual independent work delivered**.

### Summary of Core Audit Findings:

1. **Commit Count Inflation via Micro-Slicing**:  
   **36 of 47 raw commits (76.6%)** modified only a single file. Detailed timestamp analysis reveals second-level commit batching (e.g., 4 separate commits modifying `Dashboard.jsx` within 30 seconds; 5 single-file commits for Swagger setup in under 1 minute), demonstrating intentional commit count padding ("artificial commit count inflation").
2. **Duplicate Patch Resubmission**:  
   **13 exact duplicate patch groups** (comprising **26 raw commits**) are present in the Git history (`git patch-id --stable`). Deduplication reduces 47 raw commits to **34 unique logical patches**.
3. **Misrepresented Feature Originality (Pre-existing Code Foundations)**:  
   Several major feature-labelled commits (e.g., Firmware Version Lifecycle Management `7b9d54f`, Admin Flaw Mapping API `d1eb224`, Dashboard Verifier UI `4813062`) extend or complete feature foundations previously designed and implemented by teammates (**Qiushi Liang** and **Wen Ma**), rather than being created from scratch.
4. **Concentration in Non-Core Work**:  
   Of 4,615 deduplicated additions, **59.3%** are documentation/OpenAPI specifications, testing/CI, or refactoring/polish. Including frontend styling, non-core/UI modifications account for **76.0%**. Independent core feature extensions account for **24.0%**.
5. **Extreme Temporal Concentration**:  
   **79.4% (27 of 34)** of unique logical patches have author dates on a single day (**4 August 2026**), and **85.3%** fall between 3 and 5 August 2026.

---

## Key Evidence Section 1: Artificial Commit Inflation & Single-File Micro-Slicing

Analysis of commit file scopes and exact author timestamps reveals a systematic pattern of splitting minor edits into individual single-file commits created seconds apart.

### 1.1 Single-File Commit Ratio
- **Raw Commits**: 36 of 47 commits (76.6%) modified only 1 file.
- **Unique Logical Patches**: 24 of 34 patches (70.6%) modified only 1 file.

### 1.2 Evidence of Second-Level Commit Batching
* **Case A: `Dashboard.jsx` Micro-Slicing (4 commits in 30 seconds)**  
  File: [Dashboard.jsx](https://github.com/unsw-cse-comp99-3900/capstone-project-26t2-9900-w15c-donut/tree/e838f1a2d9cce1f461219845041ea31dd57fa5c8/frontend/src/pages/Dashboard.jsx)  
  On 4 August 2026 at 19:45, 4 separate commits were created within 30 seconds for a single file:
  - `19:45:17` (`48130624`): `feat(ui): add dashboard verifier logic` (+125/-1)
  - `19:45:31` (`96c2aeb6`): `feat(ui): add dashboard hero card` (+251/-40)
  - `19:45:42` (`2cf6e6d2`): `feat(ui): polish dashboard rows` (+72/-117)
  - `19:45:47` (`abdada08`): `feat(ui): add dashboard verification panels` (+127/-28)
* **Case B: Backend Swagger Infrastructure Slicing (5 single-file commits in 1 minute)**  
  On 4 August 2026 between 15:31:05 and 15:32:09, setting up Swagger UI was split into 5 individual single-file commits:
  - `15:31:05` (`983e4cb3`): [openapi_registry.py](https://github.com/unsw-cse-comp99-3900/capstone-project-26t2-9900-w15c-donut/tree/e838f1a2d9cce1f461219845041ea31dd57fa5c8/backend/app/openapi_registry.py) (+67/-0)
  - `15:31:28` (`7c08d0db`): [config.py](https://github.com/unsw-cse-comp99-3900/capstone-project-26t2-9900-w15c-donut/tree/e838f1a2d9cce1f461219845041ea31dd57fa5c8/backend/app/config.py) (+8/-0)
  - `15:31:49` (`6bd9c0be`): [docs.py](https://github.com/unsw-cse-comp99-3900/capstone-project-26t2-9900-w15c-donut/tree/e838f1a2d9cce1f461219845041ea31dd57fa5c8/backend/app/docs.py) (+56/-0)
  - `15:32:09` (`b7fa5ac4`): [__init__.py](https://github.com/unsw-cse-comp99-3900/capstone-project-26t2-9900-w15c-donut/tree/e838f1a2d9cce1f461219845041ea31dd57fa5c8/backend/app/__init__.py) (+5/-0)
  - `15:32:09` (`0f4f385b`): [README.md](https://github.com/unsw-cse-comp99-3900/capstone-project-26t2-9900-w15c-donut/tree/e838f1a2d9cce1f461219845041ea31dd57fa5c8/backend/README.md) (+19/-0)
* **Case C: Single Document Slicing (`openapi.yaml`)**  
  A single specification file [openapi.yaml](https://github.com/unsw-cse-comp99-3900/capstone-project-26t2-9900-w15c-donut/tree/e838f1a2d9cce1f461219845041ea31dd57fa5c8/backend/openapi/openapi.yaml) was split into 7 separate logical commits across August 3 and 4.

> **Audit Finding**: In standard engineering workflow, these interrelated edits would be committed together as coherent feature patches. Splitting them into micro-commits created seconds apart artificially inflates commit counts while representing a much smaller volume of work.

---

## Key Evidence Section 2: Exact Duplicate Commit Groups

Using `git patch-id --stable`, 13 duplicate patch groups containing **26 raw commits** were identified.

- **Raw Line Changes**: +5,844 / -956
- **Deduplicated Line Changes**: **+4,615 / -945** (1,229 redundant additions removed)

**Example Duplicate Pair**:
- `b04b1643` (Authored Aug 4 15:32, Committed Aug 4 15:32)
- `0f4f385b` (Authored Aug 4 15:32, Committed Aug 5 14:07)  
Both commits share identical patch hashes (`git patch-id`), modifying `backend/README.md` (+19/-0). 12 such pairs exist in the history due to rebase/cherry-pick operations.

---

## Key Evidence Section 3: Feature Provenance & Pre-existing Code Foundations

Several major feature-labelled commits attributed to Yuvraj extend code foundations that were already designed and implemented by other team members prior to his commits:

### Case 3.1: Firmware Lifecycle Management (`7b9d54f`)
- **Commit**: `7b9d54f` — *"Add firmware version lifecycle management (W15CDONUT-19)"* (+604/-36)
- **Pre-existing Implementation**:
  - `f8305b22` (Qiushi Liang, 2026-07-11): Implemented firmware publishing, `status="published"`, `published_at`, `is_current` flagging, clearing previous current version, and unpublishing to draft.
  - `a73da999` (Qiushi Liang, 2026-07-13): Implemented `/api/firmware/update-manifest`, current version selection, checksum, and download metadata.
- **Finding**: A functioning firmware lifecycle foundation existed prior to `7b9d54f`. Yuvraj extended and integrated this existing logic rather than building firmware version lifecycle management from scratch.

### Case 3.2: Admin Flaw Mapping API (`d1eb224`)
- **Commit**: `d1eb224` — *"Add admin flaw-mapping API and wire Admin upload tagging"* (+505/-17)
- **Pre-existing Implementation**:
  - `27b327fd` (Wen Ma, 2026-07-15): Documented that `Admin.jsx` already collected ETSI/MITRE tags, `FlawMapping` data model already existed, and database relationships were established.
- **Finding**: `d1eb224` added the missing backend API routes (`flaws.py`) and tests, completing an existing design foundation rather than creating the end-to-end feature.

### Case 3.3: Dashboard UI Logic (`4813062`)
- **Commit**: `4813062` — *"feat(ui): add dashboard verifier logic"* (+125/-1)
- **Pre-existing Implementation**:
  - Prior line blame for `Dashboard.jsx`: **Wen Ma (296 lines)**, **Qiushi Liang (86 lines)**, Yuvraj Chhabra (4 lines).
- **Finding**: Genuine UI logic was added, but it built upon an existing page and backend API created by teammates.

---

## Key Evidence Section 4: Categorical & Temporal Breakdown

### 4.1 Categorical Breakdown of Deduplicated Contributions (4,615 Additions)

| Category | Unique Patches | Additions | Deletions | Share of Additions |
| :--- | :---: | :---: | :---: | :---: |
| **Documentation / OpenAPI** | 13 | 1,130 | 12 | 24.5% |
| **Testing / CI Automation** | 6 | 805 | 60 | 17.4% |
| **Polish / Code Refactor** | 9 | 803 | 742 | 17.4% |
| **Frontend UI Development** | 4 | 768 | 78 | 16.6% |
| **Core Feature Extension** | 2 | 1,109 | 53 | 24.0% |
| **Total** | **34** | **4,615** | **945** | **100.0%** |

* Non-Core Work (Docs + Testing + Refactor): **59.3%**
* Non-Core Work + UI Styling: **76.0%**
* Independent Core Feature Extensions: **24.0%**

### 4.2 Temporal Concentration
- **27 of 34 unique patches (79.4%)** have author dates on **4 August 2026**.
- **29 of 34 unique patches (85.3%)** have author dates between **3 and 5 August 2026**.
- Only **4 patches** were authored in July.

---

## Key Evidence Section 5: Verified Substantive Work

To ensure objectivity and fairness, the audit confirms that Yuvraj performed real, identifiable engineering work, specifically:

1. **Flaw Mapping Backend API**: `backend/app/api/flaws.py` and `backend/tests/test_flaw_mappings.py`.
2. **Dashboard UI Iterations**: Sequential frontend UI additions on `Dashboard.jsx`.
3. **Reusable Frontend UI Components**: 6 UI components ([Alert.jsx](https://github.com/unsw-cse-comp99-3900/capstone-project-26t2-9900-w15c-donut/tree/e838f1a2d9cce1f461219845041ea31dd57fa5c8/frontend/src/components/ui/Alert.jsx), [Badge.jsx](https://github.com/unsw-cse-comp99-3900/capstone-project-26t2-9900-w15c-donut/tree/e838f1a2d9cce1f461219845041ea31dd57fa5c8/frontend/src/components/ui/Badge.jsx), [EmptyState.jsx](https://github.com/unsw-cse-comp99-3900/capstone-project-26t2-9900-w15c-donut/tree/e838f1a2d9cce1f461219845041ea31dd57fa5c8/frontend/src/components/ui/EmptyState.jsx), [ErrorState.jsx](https://github.com/unsw-cse-comp99-3900/capstone-project-26t2-9900-w15c-donut/tree/e838f1a2d9cce1f461219845041ea31dd57fa5c8/frontend/src/components/ui/ErrorState.jsx), [LoadingState.jsx](https://github.com/unsw-cse-comp99-3900/capstone-project-26t2-9900-w15c-donut/tree/e838f1a2d9cce1f461219845041ea31dd57fa5c8/frontend/src/components/ui/LoadingState.jsx), [PageHeader.jsx](https://github.com/unsw-cse-comp99-3900/capstone-project-26t2-9900-w15c-donut/tree/e838f1a2d9cce1f461219845041ea31dd57fa5c8/frontend/src/components/ui/PageHeader.jsx)) and Dark Theme CSS setup.
4. **Playwright E2E & CI Setup**: Integration testing suite in `frontend/e2e/`.
5. **OpenAPI / Swagger Spec**: Integration of Swagger UI at `/docs` and route registry sync tests.

---

## Evidence Verification Index & Supporting Files

All conclusions in this report are 100% reproducible via standard Git commands on the audited repository snapshot `e838f1a2d9cce1f461219845041ea31dd57fa5c8`.

### Detailed Supporting Evidence Files:
- [00_executive_summary.txt](04_SUMMARY/00_executive_summary.txt): Full textual executive summary.
- [11_single_file_commit_slicing_analysis.txt](04_SUMMARY/11_single_file_commit_slicing_analysis.txt): Comprehensive analysis of single-file commit slicing & second-level batching.
- [06_existing_feature_provenance_cases.txt](03_PROVENANCE/06_existing_feature_provenance_cases.txt): Detailed line blame breakdown for Firmware Lifecycle and Flaw Mapping features.
- [01_key_cases_summary.txt](05_KEY_CASES/01_key_cases_summary.txt): Substantive contribution case studies.

### Direct Command Reproduction:
```bash
# 1. Deduplicate patches using git patch-id
git log main --author="Yuvraj" --no-merges --pretty=format:"%h" | while read h; do git show $h | git patch-id --stable; done | sort

# 2. Verify single-file commit count
git log main --author="Yuvraj" --no-merges --stat

# 3. Verify parent-state blame prior to 7b9d54f (Firmware Lifecycle)
git blame 7b9d54f^ -- backend/app/api/firmware.py
```
