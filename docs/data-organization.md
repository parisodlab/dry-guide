# Data Organization

Purpose: concise lab rules for accounts, storage locations, backup, and quick actions.

---

## Storage roles (one line each)

- IBU — active analysis workspace (obtain from lab admin). Use for compute and working copies.
- BigData — permanent storage (write-once, read-many): `Archives/`, `Raw_data/`, `Shared/`, `Users/your_name/`.
- Common — shared light resources (protocols, presentations, greenhouse logs).
- p910 — gateway and temporary testing; only the `BACKUP` folder is auto-backed up (quota applies).

---

## Quick workflow (what to do)

1. Submit raw data to **ENA/NCBI** with full metadata and embargo when required.
2. Keep working copies on **IBU** and a permanent copy on **BigData → Raw_data/**.
3. Run analyses on **IBU**; test on **p910** only. When finished, move final results to **BigData** (`Users/` or `Shared/`) and push scripts to GitHub.
4. After publication, deposit to the public repository and move to **BigData → Archives/** with a README and DOI.

---

## Connection paths

- BigData (macOS/Linux): `smb://bigdata.unifr.ch/science/biol/groupe_parisod/`
- BigData (Windows): `\\bigdata.unifr.ch\science\biol\groupe_parisod\`
- Common (macOS/Linux): `smb://common.unifr.ch/biol/_Ecologie/Parisod_group/`
- Common (Windows): `\\common.unifr.ch\biol\_Ecologie\Parisod_group\`

---

## Backup rules (p910)

- Only `/media/Data/BACKUP/your_name/` on p910 is auto-backed up nightly to BigData at 17:00.
- Per-user backup quota: **1 TB**. Clean up duplicates and obsolete files; contact lab admin if you need more.
- BigData is the canonical long-term store — do not rely on p910 alone.

---

## Quick answers

- Received raw data? ENA/NCBI → IBU (work) → BigData `Raw_data/` (store).
- Where run analysis? IBU. Test on p910. Never use BigData for heavy compute.
- Finished analysis? Move final outputs to BigData `Users/` or `Shared/`, push scripts to GitHub.
- Need to share protocol/presentation? Put it on Common → `Research_doc/` or `Presentations/`.

---

## Checklist (short)

- [ ] Submit raw data with metadata
- [ ] Use IBU for analysis; BigData for permanent storage
- [ ] Version-control scripts on ParisodLab GitHub
- [ ] Place shared docs on Common
- [ ] Backup critical temp files to p910 `BACKUP/` only
- [ ] Add README and follow naming conventions

---

## Contacts

- Lab administrator — IBU accounts, quotas, storage policy
- System administrator — p910 and backup
- IT support — network drive connections

---

Last updated: November 2025
