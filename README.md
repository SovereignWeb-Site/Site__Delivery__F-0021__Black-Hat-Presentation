# Site__Delivery__F-0021__Black-Hat-Presentation

F-0021: the deck and clips for Dinis Cruz's session "Governing Autonomous Agents" at Black Hat Europe 2026 (AI Security Summit, 8 December 2026), made by AI agents.

- `delivery/`: the delivery's own record (request, team, timeline, cost, checks, the making-of) and `play/`, the page that plays the deck from the delivery's encrypted vault. No media and no key are in this repository: a private link carries the vault's read key after the #, and it stays in the browser.
- `tools/template/`: the F-0024 delivery-site template (from SovereignWebsite/AgileCell__Studio__Workshop, productions/delivery-sites/template), which builds the page.
- Build and check: `node tools/template/build.mjs delivery --out _site` then `node tools/template/check.mjs _site delivery`.
- The deck's own sources, manifest and every hash: AgileCell__Studio__Workshop, productions/black-hat/ (final/MANIFEST.md).
