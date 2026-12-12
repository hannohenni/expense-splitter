# SplitBill — Expense Splitter (PWA)

Scan a receipt, assign the items, see who owes what. A single-page Progressive Web App — no build step, no backend, no API keys.

## Features

- **Parties:** 2–12 people, stepper + editable names, each with a distinct colour.
- **Receipt upload:** drag-and-drop or file picker, images (JPG / PNG / WebP) and PDF, with an image preview.
- **Receipt scanning:** on-device OCR with [Tesseract.js](https://tesseract.projectnaptha.com/) for images and [pdf.js](https://mozilla.github.io/pdf.js/) for PDFs, with progress and friendly error messages.
- **Parsing:** tuned for German supermarket/drugstore receipts (Lidl, REWE, dm, Rossmann) and restaurant bills. VAT markers after prices (`1,79 A`, `0,75 2`, `€2,69*B`, `0,16 A *`), EAN/article-number prefixes, quantity and weight detail lines, and deposit returns are handled. Discount/coupon lines are subtracted from the item above, from items named in the coupon, or shared across the basket after a subtotal. Totals and everything after payment (VAT table, TSE/card numbers, points) are shown separately or ignored, never added as items. PDF text fragments are regrouped into visual lines before parsing. Every parsed item is editable and deletable.
- **Manual items:** add name + price by hand.
- **Assignment:** each item goes to one party (chips) or is split equally among all parties. "Split all equally" bulk action included.
- **Tip / tax:** an optional extra amount, distributed proportionally to each party's subtotal.
- **Totals:** live per-party totals with bars, grand total, item count, copy-to-clipboard summary and CSV export.
- **Currency:** EUR / USD / GBP selector (symbol and formatting only).
- **Sample receipt:** one tap loads 6 demo items so you can try the app without uploading anything.
- **Persistence:** parties, items, tip and currency are saved in `localStorage`.
- **PWA:** installable, works offline after the first visit (service worker caches the app shell).

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

> Note: service workers only register over `http(s)://` or `localhost`, not `file://`, so use a local server for the full PWA experience.

## Publish to GitHub Pages

```bash
git init
git add .
git commit -m "Add SplitBill expense splitter PWA"
git branch -M main
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
```

Then in the repo go to **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`. The `.nojekyll` file is included so GitHub Pages serves the files as-is. The site will be live at `https://<user>.github.io/<repo>/`.

## Limitations

- OCR accuracy depends on image quality — clear, straight, well-lit photos work best. Always check the parsed items before splitting.
- Scanning needs internet the first time (Tesseract.js and pdf.js load from a CDN). Once loaded, the app shell itself works offline.
- PDF text extraction works best on text-based PDFs; scanned-image PDFs fall back to no text (OCR for PDF pages is not included).
- Amounts are display-only currency formatting; no currency conversion is performed.
