# Roof Bid Calculator (prototype)

A single-page material takeoff and bid tool for a roofing contractor. Enter roof measurements and job details; the app calculates material quantities and costs from the company's own prices and produces a quote, a contract, and a supplier material list.

This is a **prototype**: plain HTML, CSS and JavaScript with no build step and no dependencies. All data is saved in the browser's local storage only, so it is not shared between devices or users.

## Run it locally

Open `index.html` in a browser. That's it.

## Host it on GitHub Pages

1. Push this folder to a GitHub repo (the files must be at the repo root).
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then save.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## What's in the app

| Tab | Purpose |
|---|---|
| Company preferences | Company info, logo, and material choices (starter strip, tar paper, nails, ridge cap, valleys, etc.) |
| Pricing | Unit prices, plus editable calculation assumptions |
| Bids | Per-job inputs; live material list, labor, markup, tax and total |
| Documents | Quote, contract, supplier material list; print / save as PDF |

## Things to confirm with the client

- **Sample data:** all prices and the sample job are made up. Replace them.
- **Assumptions:** coverage and yield numbers (bundles per square, tar paper coverage, nails per pound, step flashing pieces per foot, etc.) are starting guesses, editable under *Pricing → Calculation assumptions*. Pitch factors, waste percentages, 6 nails per shingle and the tar tube ranges come from the client's notes. The 11/12 pitch factor (1.357) was calculated, not from the notes.
- **Added inputs:** eave, rake, ridge/hip and wall flashing lengths, customer fields, pipe boots, sheathing, labor, markup and tax were not in the notes but the math needs them.
- **Labor:** modeled as a separate group (per-square install and tear-off rates). The notes ask whether it should be part of the material formula.
- **Legal terms:** the quote and contract terms are placeholder text. Have an attorney write the real language before sending anything to customers.
- **Unreadable note:** "TRFR #" next to drip edge on the logic page.

## Where the math lives

Everything is in `index.html`:

- `PITCHES`, `ITEMS`, `ASSUMP`, `TUBES`: reference data and defaults
- `calc()`: all quantity and cost formulas
- `scopeList()` and `renderDoc()`: document output

## Next steps if it becomes a real product

Saved bids, shared pricing and multiple users need a backend (for example Supabase or Firebase for logins, a database, and logo storage). Local storage can't do that.
