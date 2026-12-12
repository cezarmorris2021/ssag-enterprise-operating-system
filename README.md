# SSAG Enterprise Operating System

A GitHub Pages browser-side owner workspace for lead intake, CRM tables, pipeline tracking, task follow-up, revenue entries, assets, proposals, acquisition notes, partners, SOPs, legal/protection tracking, and local data export/import.

## Current operating status — reviewed December 12, 2026

This is a single-browser workspace. It has no sign-in, server database, encryption layer, cloud backup, team sync, live CRM connection, phone/SMS integration, payment processing, or verified financial feed. Browser records use local storage and can be lost if browser data is cleared. The page now prominently warns users not to enter credentials, payment data, health information, or confidential legal/client details. Exported JSON backups are also unencrypted; store them somewhere appropriate.

The dashboard's revenue, pipeline, cash-needed, and valuation fields are owner-entered planning records. They are not independently verified financial results, a forecast, or a valuation opinion. The operating checklist and sales script are planning aids and do not prove that SSAG services, partner agreements, compliance controls, or customer outcomes are active.

## Data handling

- Export creates a local JSON file; it does not send data to SSAG or a server.
- Import accepts SSAG JSON and normalizes identifiers; inspect an imported file before using it.
- Reset clears locally stored records after a browser confirmation.
- Do not treat the legal/protection section as secure legal document storage.

## Release note

December 12, 2026: hardened table rendering against HTML injection in stored/imported text; normalized imported collections and action identifiers; added a prominent storage/security disclosure. JavaScript syntax and HTML parsing were checked after the change. This does not provide a production backend or secure multi-user storage.
