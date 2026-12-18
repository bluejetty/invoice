# BLUEJETTY BOOK (invoice.bluejetty.ca) — working notes

The invoice / receipt book: COVER, NOTES, invoices and the LEDGER. A static
page on GitHub Pages (`CNAME` → invoice.bluejetty.ca).

## The app is plain, hand-editable HTML

`index.html` is the page itself (about 79 KB of ordinary markup). **Edit it
directly.** It used to be a single ~790 KB "bundled" export: every file gzip +
base64'd into a JSON manifest and the whole document as one JSON-escaped
string on a single line, unpacked in the browser by a loader. That was taken
apart on 18 Dec 2026 — if you find notes describing `json.loads` /
re-serialising / `</` escaping, they are out of date.

Layout:

- `assets/dc-runtime.js` — the runtime that renders the page.
- `assets/react.production.min.js`, `assets/react-dom.production.min.js` —
  React, loaded from here, not from unpkg: dc-runtime looks each CDN address
  up in `window.__resources` (set at the top of `index.html`) and loads the
  file named there. Nothing is fetched from the internet to run the book.
- `assets/doc-page.js` — the page-sized sheet component (`x-import ...
  doc-page.js`) the COVER, invoice and LEDGER pages sit in.
- `assets/industry-design-system.js` — the design system's small marker file.
- `assets/bluejetty-logo.jpg` — the logo on the COVER and the invoice.
- `assets/fonts/` — Barlow and Barlow Condensed (woff2, by weight and
  character set), named in the `@font-face` rules in `index.html`.

The application logic is the one `<script type="text/x-dc">` block near the
end of `index.html`, a single `class Component extends DCLogic`; the
`{{ … }}` bindings in the markup are filled by its `renderVals()`.

## Checking a change

There is no test suite here. Serve the folder (`python3 -m http.server`) and
drive it with Playwright (installed globally; Chromium at `/opt/pw-browsers`):
open each tab, check `pageerror` is empty, and for a print change use
`page.pdf({ preferCSSPageSize: true, printBackground: true })` and count the
pages. The unbundling was checked that way: every tab screenshot-identical
to the bundled version, the invoice printing one page of the same size.

## Ledger rows and invoices

A ledger row made by an invoice's **Send to Ledger** carries its
`invoiceId`, is read-only in the ledger, and opens that invoice when pressed.
**It is read live from the invoice** (`liveLedgerRows`): client, job lines,
totals and payments come from the invoice every time the ledger is shown,
totalled or saved, so an edit on the invoice is in the ledger at once — there
is no copy to refresh. Send to Ledger is what links a row; after that it keeps
itself up to date. A row typed by hand whose client is the start of the
invoice's (`James Redl` / `James Redl - Timberline Developments`) is taken
over by Send to Ledger rather than doubled.
A row typed straight into the ledger has no invoice. **+ Add row** on the
LEDGER opens a new invoice and tells the user to press SEND TO LEDGER when it
is complete (Send to Ledger stays outlined until then).

## Privacy

Client names, addresses and amounts live only in the book file the user
saves (and the browser's storage). Never commit a real book or put client
details in this repo.

## Saving: every save its own file, and a safety copy in between

- `bookFilename()` stamps the date and time (`Bluejetty-Book-2026_2026-12-18_1404.json`),
  so a save never becomes `Book (1).json` beside an older one, and the newest
  sorts last. jb deletes old ones by hand when the folder gets full.
- `savedSnap` is the book as last saved or opened. `unsaved()` compares it with
  `buildBookData()` now; `beforeunload` asks before a close that would lose work.
- Unsaved work is kept in localStorage (`SAFETY_KEY`) on every update (debounced)
  and on unload, and removed when the book is saved or opened. On the next open a
  yellow banner offers **Restore it** / **Discard**. Restored work counts as
  unsaved until Save Book. `loadBook()` is the one loader for a file and the copy.
## Money boxes add their own `$`

`money()` puts a `$` in front of a typed amount that lacks one — inside a
bracket (`(600)` → `($600)`, still a later phase) and after a minus (`-50` →
`-$50`). Only the sign is added; the rest stays as typed. It runs on change for
line items, payments and hand-typed ledger rows, and on display for every money
box, so older books and linked rows show the sign too. `num()` already skips
anything that is not a digit, `.` or `-`, so totals are unaffected.
