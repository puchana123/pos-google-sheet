# Smart Visual POS & Stock (`pos-google-sheet`)

A single-file Thai visual Point-of-Sale (POS) and stock management web application prototype using a **3-level SKU drill-down** workflow and **Google Sheets** as the backend database.

> **Project Context:** Built as an exploratory prototype (using an AI-assisted / vibe-coding workflow and iterated for retail usability) to validate **fast visual SKU navigation** and **Google Sheets syncing**. Together with [`voice-pos`](https://github.com/puchana123/voice-pos), it informed the design of a local-first SQLite desktop POS currently deployed in-store (private repo).

## Key Features
- **3-Level Visual SKU Drill-Down:** Fast touch-friendly navigation (`Category` → `SKU Prefix Group` → `Sub-Items Grid`) with automatic prefix grouping and display name cleanup.
- **Unit & Pack SKU Handling:** Distinguishes single-unit and pack SKUs (`isPackSku`, `getBaseSku`, `extractPackSizeFromName`) directly in the UI.
- **Google Sheets Sync:** Syncs product catalog and stock via `syncFromGoogleSheets()` with a first-run database connection modal.
- **Live Bill Summary Panel:** Real-time right-side summary panel updating as items are added.
- **Multi-Format Printable Receipts:** Print-ready modal supporting:
  - **A4 (Original + Copy)** (`a4-dup`)
  - **A5** (`a5`)
  - **80mm Thermal Receipt** (`80mm`)

## How to Run
1. Open `index.html` in a modern web browser.
2. Configure your Google Sheets / Apps Script connection when prompted by the first-run modal.

## Security Note
No credentials, API keys, or private Google Apps Script deployment URLs are committed in this repository.