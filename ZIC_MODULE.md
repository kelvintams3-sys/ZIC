# ZEISS Interactive Catalogue (ZIC)

## Module reference

- **Purpose:** Staff-operated ZEISS lens consultation catalogue for Maxiview Optometrist.
- **Primary device:** 13-inch iPad Air in portrait orientation.
- **Application type:** Static single-page web application hosted with GitHub Pages.
- **Current package:** `ZIC_STANDARD_TOUCH_SUMMARY_20261102_R7.zip`
- **Current release marker:** `2026-11-02-standard-touch-summary-r7`
- **Source of truth:** The working `ZIC` GitHub repository and the latest verified full ZIP package.

This file documents the approved structure and behaviour of the current ZIC. It is not application code and does not affect the catalogue when placed in the repository.

## Purpose and consultation flow

ZIC helps staff explain, configure, compare and price ZEISS lenses during a customer consultation.

Typical flow:

1. Home
2. Select lens series
3. Select lens type
4. Select lens design
5. Configure index, coating and options
6. Review or save the build
7. Compare lenses or saved builds
8. Review the recommendation summary
9. Print the summary or label

## Product structure

| Series | Single Vision | Digital | Progressive |
| --- | --- | --- | --- |
| ZEISS Light 2 | — | Digital Light 2 3D | Light 2 D, 3D and 3DV |
| ZEISS SmartLife PRO | PRO, Individual 3 and Young PRO | Digital Lens and Digital Individual 3 | Pure, Plus, Superb and Individual 3 |
| ZEISS ClearMind PRO | Single Vision and Single Vision Individual 3 | Digital Lens and Digital Individual 3 | Pure, Plus, Superb and Individual 3 |

Individual designs are not offered under Light 2.

## Approved category-card wording

- **Single Vision:** Remains unchanged.
- **Progressive:** “Seamless vision from near to far, at every distance.”
- **Digital:** “Clear distance vision with added support for screens and close work, suitable for reading additions up to +1.25D.”

The category descriptions must remain concise and must not mention the wearer's age.

## Current comparison behaviour

### Automatic family comparison

- Selecting a lens-type family within a series immediately shows all its designs in comparison cards.
- Family display does not add lenses to the manual comparison selection.
- Each card retains its prescription information, image, starting price, ordering requirements and Compare checkbox.
- When exactly one product is displayed, its card is centred at up to 1000 px wide: name, stars, enlarged image, price and Compare on the left; benefits and ordering requirements on the right. Below 620 px it stacks vertically. Multi-product comparison cards retain their previous layout.
- Tapping an image opens the exact product menu; Back restores the same family or manual comparison and scroll position.

### General lens comparison

- Maximum of **5 lenses**.
- Comparisons stay within the selected lens type.
- Manual selections persist through Home, category menus and series switches across ClearMind, SmartLife PRO and Light 2.
- All available lens types remain visible. Changing type asks before clearing an existing manual selection; cancel preserves it.
- Clear empties the manual selection and keeps the current family comparison open.
- A series with no matching lens type opens its available category menu.
- The selected-lens bar uses short-form blue chips, such as `CMP PROG Pure`, `CMP PROG Superb` and `CMP PROG I3`.
- The old **Difference RM…** output has been removed.
- Products with images open their exact lens configuration menu from the image; their product names are plain text.
- Products without images have no image placeholder or options button. Their tappable product names open the options menu and support keyboard access. Five products currently have no image.
- For ClearMind Single Vision, the separate title-end information button opens only the assigned official page: D page 8 for Single Vision PRO; E page 2 for Single Vision Individual PRO. Closing it preserves the current comparison and scroll position.
- The menu shows **‹ Comparison** so staff can return directly to the same comparison.
- Selected lenses and comparison scroll position are preserved when returning.

### Saved-build comparison

- Up to **5 builds** can be saved during a consultation.
- **2 or 3 saved builds** can be selected for the final build comparison.
- Three builds render as three independent quotation-style cards with separate totals.
- Saved builds may come from different series and keep their own lens, index, coating, options, frame price and grand total.
- Activating a saved build restores its own frame price.
- Complimentary options use the same crossed-out price and blue **COMPLIMENTARY** pill used in the normal summary.

## Pricing and summary behaviour

- Prices are displayed in Malaysian Ringgit.
- Supported indices are product-dependent and include `1.50`, `1.60`, `1.67` and `1.74`.
- PhotoFusion X is normally a **RM500** upgrade.
- i.Scription is normally a **RM100** upgrade.
- Long-pressing an eligible option toggles its complimentary state.
- A complimentary option contributes RM0 to the total while retaining its crossed-out normal price.
- An optional frame price is included in the Grand Total.
- The single Grand Total panel and comparison Total panels use:
  - Background: `#F1F6FD`
  - Border: `#C9D9EE`
  - Active background: `#E8F1FC`
  - Dark navy price text

## Current image mappings

The three product images below use a **640 × 500 px** canvas:

| Product | Asset |
| --- | --- |
| ZEISS ClearMind PRO Digital Lens | `assets/images/cm_digital_superb.png` |
| ZEISS ClearMind PRO Digital Individual 3 | `assets/images/cm_digital_individual.png` |
| ZEISS Digital Light 2 3D | `assets/images/light2_digital.png` |

Additional approved image behaviour:

- The Light 2 Digital artwork is visually scaled to match the ClearMind images.
- ZEISS Digital Light 2 3D displays **★★**.
- The ClearMind hero artwork uses uppercase **ZEISS**.
- Current ClearMind hero asset: `assets/images/7f1bd72abbc3359f.png`.

### ClearMind Single Vision images and information

| Product | Approved artwork | Title-end information page |
| --- | --- | --- |
| ZEISS ClearMind PRO Single Vision | `assets/images/cm_single_vision_pro.png` | Page 8 of `D_ZEISS RRP 2026 - ClearMind.pdf` |
| ZEISS ClearMind PRO Single Vision Individual 3 | `assets/images/cm_single_vision_individual_pro.png` | Page 2 of `E_ZEISS RRP 2026 - ClearMind Indi.pdf` |

The approved artwork uses matching landscape proportions in the existing comparison and detail image stages. Single Vision retains the supplied larger-source diagram. Individual uses the black frame and blue data network, the large 12.5 MILLION DATA POINTS message and “A lens tailored to you.” The removed “Research into how people see” callout and arrow are absent.

Individual's comparison heading is “12.5 million data points. Tailored to you.” Its Details also explain how ZEISS combines personal measurements with research into everyday visual behaviour to tailor the lens to visual needs, facial anatomy and the chosen frame.

Each new information PDF contains only its assigned source page and uses the matching existing rendered page for reliable display. Prescription availability remains accessible separately in the two products' Details screens. Other products retain their existing information and prescription controls.

## Features that must be preserved

- Product-specific pricing and power-range information.
- “Why this lens” information.
- Product PDFs and continuous rendered PDF pages.
- ClearMind sub-hero slide viewer.
- i.Scription interactive demonstration and information page.
- PhotoFusion X colour selection and index availability.
- Standard finger and stylus navigation, without consultation drawing or two-finger clearing.
- Tap-to-zoom disabled on single-summary and saved-build quotation screens; ordinary scrolling retained.
- Saved consultation builds.
- General lens comparison and final build comparison.
- Summary printing and Bluetooth label-print workflow.
- Complimentary option long-press behaviour.
- Direct comparison-image navigation and return-to-comparison state.

## Repository structure

```text
ZIC/
├── index.html
├── assets/
│   ├── images/
│   ├── pdfs/
│   └── pdf_pages/
├── trigger/
│   └── deploy.txt
└── ZIC_MODULE.md
```

Current verified asset counts:

- 159 image files
- 41 PDF files
- 140 rendered PDF-page images

`trigger/deploy.txt` is retained to trigger a fresh GitHub Pages deployment when required.

Do not commit any of the following:

- ZIP packages
- `.DS_Store`
- `__MACOSX`

## GitHub Pages deployment

The repository settings are:

- **Repository:** `ZIC`
- **Branch:** `main`
- **Publishing folder:** `/(root)`
- **Entry file:** lowercase `index.html`

Deployment procedure:

1. Extract the latest verified ZIC ZIP.
2. Copy `index.html`, `assets` and `trigger` into the local `ZIC` repository root.
3. Replace the existing versions when prompted.
4. Keep ZIP files, `.DS_Store` and `__MACOSX` out of the commit.
5. Review the changed files in GitHub Desktop.
6. Commit to `main`.
7. Click **Push origin**.
8. In the GitHub repository, open **Settings → Pages → Visit site**.
9. Allow up to 10 minutes for GitHub Pages to publish, then refresh the catalogue.

The normal project URL follows this pattern:

```text
https://<github-username>.github.io/ZIC/
```

## Technical notes

- The catalogue is a static client-side application; it has no customer database or server-side component.
- GitHub Pages serves it over HTTPS.
- PDF viewing uses PDF.js `3.11.174` from cdnjs and local files under `assets/pdfs` and `assets/pdf_pages`.
- All repository content hosted through GitHub Pages should be treated as public. Do not add customer or patient data.
- Bluetooth printing must be tested on the actual iPad/Bluefy workflow after changes affecting printing.

## Change-control rules

Before changing ZIC:

1. Inspect the supplied working package and confirm it is the latest deployed baseline.
2. State whether any additional files or screenshots are required.
3. Preserve every unrelated feature, price, image, PDF and interaction.
4. For requested visual changes, obtain mockup approval before coding when instructed.
5. Make the smallest necessary change.
6. Verify the final ZIP itself, not only the working folder.
7. Confirm file count and identify every changed file.
8. Test on the target iPad layout where the change affects touch, Apple Pencil, Bluetooth or portrait spacing.
9. Use a uniquely named release file when browser or download caching may cause confusion.

## Minimum release test checklist

- Home and all three series open correctly.
- Single Vision, Digital and Progressive category cards display correctly.
- Approved Digital and Progressive descriptions are present.
- Updated ClearMind and Light 2 Digital images display at the intended visual scale.
- ZEISS Digital Light 2 3D shows two stars.
- General comparison accepts five lenses and rejects a sixth.
- Saved-build comparison accepts three selected builds and rejects a fourth.
- General comparison uses short-form chips and has no Difference output.
- Comparison images open the exact lens menu; image-free product names open the menu.
- ClearMind Single Vision and Individual information buttons open only D page 8 and E page 2 respectively, without entering options or altering the comparison.
- **‹ Comparison** restores the same comparison and scroll position.
- Complimentary pricing does not overlap and totals correctly as RM0.
- Single and comparison Total panels use the approved pale-blue highlight.
- PhotoFusion X and i.Scription pricing and complimentary states calculate correctly.
- PDFs, ClearMind slides and the i.Scription demo open correctly.
- Summary and Bluetooth printing remain functional.
- No missing-image or missing-PDF requests appear.
- GitHub Pages loads the new release after push and hard refresh.

## September 2026 cumulative update

The current release includes:

- Uppercase ZEISS branding in the ClearMind hero.
- Corrected ClearMind Digital Lens and Digital Individual 3 images.
- Added and visually resized Light 2 Digital image.
- Two-star label for ZEISS Digital Light 2 3D.
- General comparison increased from 3 to 5 lenses.
- Saved-build comparison increased from 2 to 3 builds.
- Difference output removed.
- Short-form general-comparison chips added.
- Direct comparison-image navigation with return to Comparison.
- Corrected complimentary option styling in build comparison.
- Pale-blue Total panel treatment.
- Concise Progressive and Digital category descriptions without age references.


## October 10, 2026 release verification

Changed release files: `index.html`, `trigger/deploy.txt`, and this `ZIC_MODULE.md` (included in the ZIP). All original image, PDF and rendered-page assets remain byte-identical.

Ten automated behavioral checks passed against the packaged HTML: all families, cross-series selection through Home, comparison return navigation, cancelled/confirmed lens-type changes, Clear behavior, five-lens limit, deselect-all behavior, and three saved quotations with independent frame totals and complimentary options. Both inline scripts load successfully.

No browser automation was available in this session. Actual iPad layout, touch interactions, Apple Pencil and Bluetooth printing were not exercised. Prices and printing implementation are otherwise unchanged; saved-build comparison now includes the previously omitted frame amount.

## October 10, 2026 R2 layout update

Single-product comparison views now use the approved compact, centred two-column card. The enlarged image stage is 270 px high, or 240 px on narrow screens. Multi-product alignment spacing is not applied to a lone design. Cross-series comparison, prices, images, PDFs, saved builds and printing retain the earlier October release behavior.

The final ZIP retains 339 files. Only `index.html`, `trigger/deploy.txt` and `ZIC_MODULE.md` differ from the earlier October package. All 336 assets are byte-identical. The existing ten behavioral checks pass against the packaged HTML. Browser and actual iPad visual testing remain unavailable in this session.

## October 10, 2026 R3 options access fix

Every comparison product name now opens its exact lens options menu. The seven products without images also show a Choose options button. The prescription information icon and Compare checkbox remain separate controls. Family and manual cross-series comparison return behavior is preserved.

Twelve behavioral checks pass against the final ZIP HTML, including opening all 21 product names, opening the seven products without images, and returning from an image-free product to the same manual cross-series selection. Browser and actual iPad testing remain unavailable. The package retains 339 files and all 336 assets unchanged.

## October 12, 2026 R4 name-only options access

Removed the Choose options control entirely, including its empty image-sized area and styles. Products without images now place the starting price and details directly below the product tagline. Product names retain the working options-menu navigation. Products with actual images still open from either the name or image.

The final package has 339 files. Only `index.html`, `trigger/deploy.txt` and `ZIC_MODULE.md` differ from R3; all 336 assets are byte-identical. Twelve behavioral checks verify existing comparison flows plus all 21 tappable product names, no placeholder for the seven products without images, and return to the same manual cross-series selection. Actual iPad visual testing remains unavailable in this session.

## October 12, 2026 R5 ClearMind Single Vision update

Added both approved Single Vision graphics, the Individual heading and Details explanation, and separate title-end information buttons in comparison and Details. Single Vision opens only D page 8; Individual opens only E page 2. Existing prescription availability is retained as a text link under Ordering Requirements in Details.

Across the catalogue, products with images open their options from the image only. The remaining five products without images retain tappable names and keyboard access. Comparison state and return navigation remain intact.

The final full package has 343 files. Changed existing files: `index.html`, `trigger/deploy.txt`, and `ZIC_MODULE.md`. Added files: `assets/images/cm_single_vision_pro.png`, `assets/images/cm_single_vision_individual_pro.png`, `assets/pdfs/clearmind_single_vision_page8.pdf`, and `assets/pdfs/clearmind_single_vision_individual_page2.pdf`. All 336 original assets are byte-identical to R4.

Eleven automated behavioral checks passed against the final packaged HTML, covering both scripts, all series and families, image-aware name navigation, approved artwork and Details copy, exact information-page routing, unchanged comparison state and scroll, retained prescription pages, cross-series return navigation, comparison limits, three saved builds with independent totals, local asset availability, and unchanged pricing/requirements/benefit lists. The two extracted PDF pages were rendered and visually inspected. Browser automation was unavailable, so actual iPad layout, touch, Apple Pencil and Bluetooth printing were not exercised.


## November 2, 2026 R6 Light 2 print correction

Fixed the case-sensitive 3Dv print match. The catalogue product name ends in uppercase `3DV`, so the old match omitted the design and printed `Prog 1.50`. The label now prints `Prog 3Dv 1.50`, using the selected index. Progressive D, Progressive 3D and Digital 3D already printed their corresponding designs correctly and remain unchanged.

The starting R5 HTML was byte-identical to the live GitHub Pages HTML retrieved during this update. Only the 3Dv matching flag and release metadata changed in the HTML. No pricing, product data, label layout, Bluetooth transport or other application behavior changed.

Verification ran against the final ZIP HTML: both inline scripts compile, the old 3DV failure is reproduced against R5, and all 21 products pass 1,808 configuration comparisons covering supported indices, applicable coatings, PhotoFusion X, i.Scription, complimentary states and frame prices. These include 720 Light 2 configurations checked against both the generated native TSPL command and text label output. Every non-3Dv product's output is byte-identical to R5. Uppercase, mixed-case and lowercase 3Dv names match correctly.

The full ZIP retains 343 files. Changed files: `index.html`, `trigger/deploy.txt` and `ZIC_MODULE.md`. All 340 assets are byte-identical to R5. Browser rendering and physical iPad/Bluetooth printing were not exercised; the actual generated printer commands were checked.


## November 2, 2026 R7 standard touch and summary zoom update

Removed the consultation annotation canvases, pen drawing handlers, two-finger clearing gesture and annotation reset calls. Pen input now follows the normal browser interactions, including PDF swipes, with no custom drawing interception.

Single-summary and final saved-build comparison screens apply `touch-action: manipulation` to the body, including surrounding blank space, sticky totals, build chips and the frame-price keypad. This disables double-tap zoom while allowing normal scrolling and intentional pinch zoom. The rule is removed when navigating to other screens. No global viewport zoom restriction or replacement click handler is introduced.

The full ZIP retains 343 files; only `index.html`, `trigger/deploy.txt` and `ZIC_MODULE.md` change. All 340 assets remain byte-identical to R6. The R6 3Dv print correction remains included. Automated verification checks both scripts, annotation removal, quotation screen touch-mode changes, summary/frame/options flows, comparison navigation and unchanged product data and printing code. Physical iPad/Bluefy touch behaviour has not been exercised.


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

## R11 — Comparison ordering and consultation reset affordance
- Drag the six-dot handle on a comparison header to move its full column. On narrower layouts the handle is in the card title. A short movement threshold avoids incidental activation; keyboard left/right also works. Ordering is held separately per family/category or selected comparison category; newly included lenses append to the retained order. Explicit new consultation clears ordering. Product IDs continue to own pricing and overrides.
- Home reset is a muted circular-arrow icon with a 44px touch target and existing confirmation. It resets consultation data, not the browser page.
- No changes to the R10 pricing or printing functions, or assets. Chromium mouse and emulated touch tested; physical iPad and printing not tested.

## R12 — Quiet utilities and selected-lens removal
- Shared frame control: borderless `Frame + Add` or tappable amount; no Edit label. Existing Clear action remains in muted text. Both normal and overlay panels share the same renderer.
- Hold a manual comparison selection chip for one second to remove it. Short taps do not remove; movement over 9 CSS pixels, cancellation or loss of pointer capture cancels a pending hold. Delete/Backspace is the keyboard alternative. No confirmation or delete icon.
- Removal via chip, comparison tick, or clearing manual selection also discards the removed lens's temporary override and manual comparison ordering entry. Re-selecting appends it, linked to current shared settings; existing compatibility checks still apply. Other overrides, frame price and selected ordering remain intact. Automatic family comparisons still show the full family.
- A single borderless grey shared-settings gear now sits in its own right-aligned sticky toolbar, outside all lens columns. Drag handles and information icons remain on each lens. Existing mobile breakpoint and shared settings overlay are retained.
- R11 remains the rollback package. Chromium mouse/touch emulation passed; physical iPad, external PDF and physical printing remain unverified.

## R13 — Automatic price ordering and Light 2 Digital wording
- Light 2 Digital only: Clear distance vision with enhanced near comfort for screens and close work. Available in +0.50 D and +1.00 D additions.
- Family and selected comparisons automatically order by the displayed configured grand total (unavailable last, equal prices stable). Existing manual drag order remains for the same selection; a changed selection returns to automatic order. Saved-build comparisons order by actual saved totals. No new controls.
- R12 is the rollback package.
