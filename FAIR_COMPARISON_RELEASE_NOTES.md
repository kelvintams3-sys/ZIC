

# Fair Comparison staged release notes — 27 November 2026

## R8 — Consultation frame ownership
- One frame price per current consultation. Changing or clearing the frame updates every temporary saved build by replacing only its frame component; lens configurations and lens charges are retained.
- Activating a saved alternative does not restore a historical frame price.
- Explicit New consultation button on Home with confirmation. Clears current frame price, temporary builds, compare ticks, complimentary and photo-picker states. Home/back navigation alone does not clear the session.
- Existing comparison UI and pricing/printing engine unchanged.

## R9 — Unified fair comparison
- Family and manually selected cross-series comparisons use the same shared configuration panel. Enter frame, index, coating, clear/PhotoFusion, colour and i.Scription once; quote totals are computed using the original R7 total() and summaryGrandTotal() functions, without changing RRP data.
- Linked by default. Each card has Customise/Link to shared. Use the existing lens artwork or name to open the individual configuration; changes carried back become a custom override. Frame remains consultation-wide even for custom lens options.
- Incompatible linked configurations show an unavailable state and no total; common settings filtered to available combinations. Explicit confirmation required before applying common clear recovery defaults. No silent substitutions after selection.
- Save Build is no longer required for normal design comparisons. It remains in an optional expandable panel for same-design/different-configuration comparisons; original saved-build capacity and compare limits retained.
- New consultation also clears shared settings and per-lens overrides. Existing summary and print paths retained.

## R10 — Sticky lens headers and consultation navigation
- Tablet/desktop comparison columns (viewport above 900 CSS px): title and shared configuration scroll away; series/design name remains sticky, aligned to columns. Settings shortcut opens a dialog without scrolling to the beginning. Original artwork or name still opens product detail.
- Narrower viewports retain existing wrapped card titles, rather than displaying misleading sticky column labels.
- Comparison bar sits above fixed series navigation; optional saved-build strip still accessible.
- Existing R7 assets, product descriptions, pricing tables, total functions, print code and general cross-series tick limits are retained.

## Test scope and limitations
Tests ran in Chromium at a 1032 × 1376 CSS-pixel tablet viewport. Automated function checks were supplemented by a tap-through UI test for R10; these are not real recruited optometrist/customer usability sessions. External PDF.js loading was bypassed in the test harness only because network/file navigation was restricted; the deployed HTML retains the original PDF.js reference. Physical iPad Safari/Bluefy behaviour, PDF brochure rendering and actual Bluetooth printing have not been verified. The R7 printer/TSPL functions, RRP data, and existing total calculation functions were checked for exact source equality. Real-world review should include a print and the same customer scenario before live rollout. Do not deploy all revisions at once: use each independently as a complete package and retain the previous working ZIP for rollback. Temporary saved alternatives are not invoices; their frame amounts track the current consultation. No GitHub deployment was performed.

## Automated checks for this revision

```text
PASS home boot
PASS saved frame synchronised
PASS saved totals correct
PASS activate does not restore old frame
PASS remove frame all totals
PASS reset temporary data
PASS family quotes all four lenses
PASS shared options and frame
PASS cmpure summary parity
PASS cmplus summary parity
PASS cmsuperb summary parity
PASS cmindprog summary parity
PASS individual override and complimentary retained
PASS relink
PASS incompatible index flagged without silent substitution
PASS common index recovers comparison
PASS mixed-series PhotoFusion quotes
PASS Light matrix summary parity
PASS frame keypad UI updates quotes
sticky top 0
PASS sticky header locks
PASS settings shortcut
PASS frame pad from overlay
PASS close overlay
PASS new consultation clears shared and custom
No browser page errors
```

## Tap-through UI tests

```text
PASS tap-through: family, shared frame/index, two-lens comparison, cross-series third lens
PASS five cross-series columns without viewport overflow
PASS image-to-detail-to-summary tap-through; no re-entry
PASS new consultation button clears current session
No browser page errors
```

## R11
Discreet reset icon and drag-to-reorder in the unified comparison. Dedicated handle (no long press required), movement threshold, pointer capture and cancellation, keyboard fallback. Order resets on new consultation. Existing saved-build comparison is unchanged.
Tests: family/cross-series selection, five columns, mouse drag first to last, emulated touch drag last to first, header/card alignment, per-product price parity, keyboard arrows, detail/summary navigation, reset confirmation accept/cancel and state clearing. No browser errors in mouse tap-through. Physical iPad/WebKit and printer not tested.

## R12
Frame utility styling, one-second hold to remove manual comparison chips and reset individual overrides, independent sticky shared-settings gear. Clear frame action is retained as muted text. No changes to pricing/print engine or assets. Regression checks: five cross-series columns, drag order/alignment and price identity, detail/summary navigation, reset; emulated touch drag and cancellation. New checks: add frame, tap amount, cancel edit, short tap and movement cancellation, touch hold, preserve other override/order, re-add linked and appended, independent gear at sticky scroll position, overlay frame clearing. No page errors. Sticky locking tested at 1032 x 1200 where page had enough scroll range. Physical iPad and printer not tested; external PDF.js omitted in test harness only.

## R13 — Comparison controls and shared coating

- The top edge of each lens card shows **+ Compare** or **×**. The sticky lens header carries those same actions on wider screens. Removing a lens and adding it back brings its custom quote back into the selection.
- **Compare (n)** appears beside the family tabs on series pages and activates at two selections. In the open comparison, the family tabs take you back to series browsing and **×** removes the selected lens in place.
- **Clear selection** is available in expanded Shared configuration.
- A carried coating that cannot be priced for a linked lens falls back to the lowest-priced compatible coating shared across the series at the chosen index and options. Light 2 Chrome switches to DuraVision Plus Platinum when opening SmartLife PRO or ClearMind. The comparison recalculates the linked lens totals as soon as the series opens.

Automated checks reproduced the R12 coating warning and exercised the R13 series navigation, selection removal and recovery, shared frame price, Digital options, summary totals, and TSPL output. Physical iPad and printer checks are pending.
