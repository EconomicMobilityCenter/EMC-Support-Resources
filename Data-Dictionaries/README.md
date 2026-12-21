# Data Dictionaries

Standard data dictionaries for EMC products. The Support Hub portal reads these files directly from raw.githubusercontent.com.

- **One file per product**, named by product key (for example `ccmr-ww.json`).
- **`release`** controls who sees it in the portal:
  - `"admin"`: only the internal admin view (`?org=internal`).
  - `"partners"`: every org, filtered by the org's tags.
- **In `columns`:**
  - `p: 1` means the column is Promise only.
  - `np` holds the sources non-Promise partners use instead. `np: null` means the column is hidden for non-Promise partners.
  - `ok: 1` means the source is confirmed. Anything without `ok` shows a "Needs review" badge in the admin view.
- **In `files`:** keys that start with `x_` are sources that are not in the EMC data model yet.
- **Source of truth for file specs:** https://economicmobilitycenter.github.io/emc-data-model/
- **Review owner before release:** CyLynn (PROD-784).
