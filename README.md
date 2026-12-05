# BIDC Bank Siem Reap — Equipment Audit & Handover Dashboard

Multi-user equipment audit & handover management system for the BIDC Bank
Siem Reap branch (194 assets, contract BIDC/271025/HDKT).

## What's inside

- `index.html` — the full dashboard (single self-contained file, no build step)
- Asset audit with verified quantities, statuses, notes and photo capture
- Multi-user cloud sync via Google Sheets + Google Drive, backed by a Google
  Apps Script Web App (the endpoint URL is already embedded in the file)
- Handover workflow, audit logs, and per-role accounts (Admin, Auditor, Viewer)

## How to use

1. Download `index.html` from this repo.
2. Open it in a browser, or serve it locally (`python3 -m http.server 8000`
   then open http://localhost:8000) so the cloud sync works.
3. Log in with one of the accounts shown on the login screen
   (navin.chhuk, admin.bidc, auditor.mep, auditor.furn, viewer.mgmt).
   The default password is shown on the login screen itself.

Cloud sync writes to the `BIDC_SiemReap_Audit_DB` sheet (tabs
`Master_Assets` / `Audit_Logs`) and stores audit photos in the Drive folder
`BIDC_SiemReap_Audit_Photos`.

## Why this repo is private

The dashboard file embeds the live Apps Script Web App URL, and that Web App
is deployed with "Anyone" access — anyone with the URL can read and write the
audit sheet. Keep this repo private and do not share the endpoint URL.
