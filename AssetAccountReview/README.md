# Asset Account Report Builder

A single-file, browser-based tool that turns a Fortinet support portal asset
export into a polished, customer-facing account report — covering coverage
status, renewal timing, and hardware/software refresh risk.

Everything runs client-side in `asset-estate-report-builder.html`. There is
no server, no build step, and no data leaves the browser: `.xlsx` parsing,
report generation, and PDF export all happen locally.

## Usage

1. Open [asset-estate-report-builder.html](asset-estate-report-builder.html) directly in a browser (double-click it, or serve it statically — no build required).
2. Under **Build report**, enter the customer name and (optionally) who the report is prepared by, then select the customer's asset workbook (`.xlsx`/`.xls` exported from the Fortinet support portal).
3. Optionally add:
   - A **software lifecycle workbook** and/or **vulnerable products workbook** (each joins to the asset export on Serial Number).
   - Free-text **notes** (blank line = new paragraph, leading `-` = bullet).
4. Click **Refresh lifecycle** to pull the current Fortinet Hardware LifeCycle feed (opens `support.fortinet.com/rss/Hardware.xml` in a popup — copy the XML and paste it back in) so hardware end-of-support/end-of-life milestones are merged into the refresh-risk section.
5. Review the **Bottom line steps** checklist — every applicable next step is included by default; uncheck anything that doesn't fit this account.
6. Click **Generate report**. From the report view you can **Save HTML** (a self-contained copy) or **Print / Save as PDF**.

## Expected workbook columns

**Asset export (required)** — header row can be anywhere in the sheet:
- `Serial Number`
- `Product Model`
- `Description` (read as the site/location code)
- `Unit Expiration Date`
- `Registration Date`

**Software lifecycle workbook (optional):**
- `Models`, `End of Engineering Support`, `End of Support`, `Serial Number`, `Product Model`

**Vulnerable products workbook (optional):**
- `Reference ID`, `Name`, `URL`, `Serial Number`, `Product Model`, `Decommissioned`

## Report sections

The generated report is built as numbered sections; optional sections are
skipped and the rest renumbered automatically when their inputs aren't
provided:

1. Executive summary
2. Account composition
3. Coverage status
4. Renewal and budget timeline
5. Refresh risk and lifecycle exposure
6. Software lifecycle *(if a software lifecycle workbook is supplied)*
7. Vulnerability exposure *(if a vulnerable products workbook is supplied)*
8. Notes *(if notes text is entered)*
9. Bottom line and next steps

## Notes

- Parsing and `.xlsx` reading are powered by a bundled copy of SheetJS (`XLSX`), inlined in the HTML file — no external script dependencies at runtime other than the Google Fonts stylesheet.
- The `fabricbom-plugin-meta` `<script>` block at the top of the file declares this as a plugin (`name`, `category`, `icon`, `version`, `description`) for discovery by the broader FabricBOM Tools set.
