# TTDO

The Decision Office website.

- `The_Decision_Office_v5.html`: the revised public site
- `original/The_Decision_Office_4.html`: the untouched original (v4)
- `desk/index.html`: **Decision Desk**, a private workspace for engagements (not linked from the site)
- `RELEASE_NOTES.md`: what changed, what was tested, and what's still open

## Decision Desk

A Notion-style workspace with Word-like documents and spreadsheets, built for running engagements.

- **Documents:** headings, bold, italic, lists, checklists, quotes, tables and links. Type `/` on an empty line for the block menu.
  - Templates: Decision Brief, Decision Screen notes, Decision Autopsy.
  - Download as Word (`.doc`), or print to PDF.
- **Sheets:** an editable grid with formulas (`SUM`, `AVERAGE`, `MIN`, `MAX`, `COUNT`, `ROUND`, `SUMPRODUCT`, `WEIGHT` for A–D grades, and + − × ÷ with cell references).
  - Templates: Evidence Ledger (grade weights and weighted totals), Options × Criteria, Assumption Map, Decision-Date Ledger.
  - Formulas follow their cells when you insert or delete rows and columns.
  - Download as CSV for Excel or Google Sheets.
- **Organising:** group files by engagement, search titles and text, and duplicate or delete files.

**Storage:**
- **Opened in the Claude app** (the published page): each file is saved to that person's private storage on their Claude account. Nobody else can read it, the artifact's owner included, and a copy stays in the browser.
- **Opened as a plain file:** files are saved in that browser only (localStorage). Nothing is sent anywhere.
- When a browser holds files your account doesn't have yet, the Desk offers to save them to your account.
- Use **Back up** to download one file holding everything, and **Restore** to load it on another computer or browser.
- Clearing site data or using a private window loses anything that isn't backed up.

**Opening it:** double-click `desk/index.html`, or host it anywhere. The page is marked `noindex`, and the public site doesn't link to it. Anyone who has the address can open the empty tool, but your documents live only in your own browser.
