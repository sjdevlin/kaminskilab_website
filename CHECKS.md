# Draft verification

Checked 2 December 2026.

## Workshop and source content

- Complete attached morning transcript reviewed through the final publication discussion; source line references and unresolved choices recorded in REVIEW.md.
- Introductory paragraph retained verbatim from the live prototype.
- 5 scale panels, 13 current people, 97 graduate/former-role records and all 276 publications retained.
- Unknown expertise, portraits, alumni dates and affiliations are not fabricated.
- All 20 copied assets downloaded successfully; original URLs and content digests are recorded in assets/SOURCES.json.

## Static checks

- JavaScript syntax check passed.
- All local HTML references, media paths and fragment destinations checked; no missing files, missing anchors or duplicate IDs.
- Local HTTP preview returned 200.
- No domain file or deployment workflow added.

## Browser checks

- Viewed opening page at phone (390 × 844) and desktop (1440 × 1000) widths.
- No page-level horizontal overflow observed at the phone width. Alumni table scrolls inside its own region.
- Research tabs change visible panel; Right Arrow keyboard navigation advances the scale and hides the previous panel.
- Publication search: “ERnet” returns 1 match; an unmatched query returns 0.
- Combined year 2025 and AI topic filters return 2 matches.
- Alumni expands and exposes all 97 records.
- Phone menu opens and closes after selecting a section link.
- No broken image elements observed in the loaded page.

The browser connection became unavailable during a final follow-up check after adding direct technology-to-publication filter links and hiding the redundant desktop menu button. Those small additions passed syntax/source checks, but their final browser retest could not complete. Individual profile destinations passed file/link checks; their rendered layout was not independently browser-tested. Movie playback, all external DOI/download links, reduced-motion preference and screen-reader operation were not exhaustively tested. This is a review draft, not an accessibility certification or a fully audited publication database.

## Feedback revision checks

- Viewed at 390 × 844 and 1440 × 1000; phone document width stayed within the viewport.
- Research carousel moved between examples; scale selection reset visible panels correctly. Confirmed a method link opens the dedicated DNA-PAINT page.
- Technology AI publication link applied its filter (9 matching records, 5 initially visible). Clearing it and expanding showed 25 of 276.
- Biology expertise filtering showed 3 members; reset restored all 13.
- Static local paths, fragments and duplicate IDs checked across homepage, profile and method pages: passed. JavaScript syntax passed.
- Video files retain H.264/yuv420p compatibility (cold-cell sample inspected). Viewport-triggered muted playback and pause controls are implemented; the embedded review browser did not confirm actual playback during inspection (readyState 0), so automatic playback needs checking in the reviewers' normal browsers. Native controls and poster images remain available.
- Source images were retained at less aggressive display sizing rather than upscaled or artificially enhanced.

## Presentation revision checks

Viewed the updated splash at 1440 × 1000 and 390 × 844. The desktop headline fits one line and the phone layout wraps without horizontal overflow. Verified all six technology media areas are 230px high, with subject labels first; missing images have explicit placeholders. Scale controls measured about 47px high on desktop. No copy-email buttons remain. Side-arrow carousel changed from example 1 to example 2. JavaScript syntax and whitespace checks passed.

## Heading and controls revision

Checked the two-line splash at 1440 × 1000 and 390 × 844. First line is white and 15% larger; second line retains its previous size and highlight colour. Phone layout has no horizontal overflow. Brand subtitle has normal font weight (400). Verified no custom pause-animation or copy-email buttons remain, the blank Collaborators disclosure opens, and the chevron carousel advances to example 2. Research scale labels are centred and vertical padding increased from .30rem to .33rem. Native video controls remain available.

## Stylesheet consolidation

Replaced the minified stylesheet and accumulated revision blocks with labelled component sections and consolidated responsive rules. Removed obsolete example, pause/copy button and undo rules. Simplified the heading clamp formulas and introduced --hero-heading-size to make the hero's inherited sizing explicit. Only the functional hidden-attribute rule retains !important.

Compared 30 computed style properties across about 2,000 homepage elements at 390px, 800px and 1440px viewport widths before and after: no differences. This is a behaviour-preserving refactor; no markup or content changed. The hero contains an h1, not an h2. Its two spans inherit the hero heading size, with hero-first scaled to 1.15em.

## Portrait, font and hero-width corrections

Removed the embedded people stylesheet from index.html and consolidated its current layout into the people section and existing responsive block in styles.css. Removed obsolete leadership/assistant overrides, serif font choices and circular portrait styling. All text inherits Inter with the existing system sans-serif fallback. Preserved all page content and uploaded assets; verified index.html is identical after excluding the removed style block.

Browser checks at 1440px and 390px confirmed the text family is consistently Inter/system-ui/sans-serif, portrait border radius is 0px, Clemens' portrait is larger than Karen's, and there is no page-level horizontal overflow. Hero introduction width is 720px at a 1440px viewport; below 800px it fills the available content width (335px on the checked phone viewport). Other text-width caps and letter-spacing declarations remain absent.

## Simpler paragraphs and smaller leader portrait

Removed leader-bio, support-bio and support-role paragraph classes and their special rules; contact links reuse the existing email class. Clemens' portrait is reduced by 25%: 340px to 255px on desktop, 240px to 180px on phones. His name is now 24px. The hero-first size is the shared upper limit for other large headings, including profile-page h1 headings.

Browser checks at 390, 800, 1100 and 1440px found no rendered homepage text larger than hero-first and no horizontal page overflow. Portrait widths and the 24px name size were verified at each breakpoint. No page content or image files were replaced.

## Header logo

Added the approved Airy-pattern logo to the left of the two-line brand. Its height is derived from the title/subtitle font sizes and line height, so it follows both responsive sizes. Browser measurements: logo 44.72px versus text 44.71px at 1440px viewport; both 38.48px at 390px. Confirmed image loaded and no horizontal page overflow. Logo alt is empty because the adjacent brand text already supplies the home link's accessible name. Page content otherwise unchanged.
