# CBBIO editorial redesign — working prototype

Open `index.html` in a browser. This is a self-contained static site, with the original member photos, original cube artwork and full CV preserved.

## Design choices
- Biological questions lead the homepage; machine learning appears as a method.
- Editorial typography (Newsreader / DM Sans), warm paper palette, muted forest green and terracotta accents.
- Original CBBIO cube illustration retained and credited to Aida Arcas.
- No invented group photo, citations, or achievements.
- Publication and personnel content retained from the supplied original.

## Before publication
- Review current member names and roles, alumni, project dates, and links against the current group roster.
- Replace or supplement the cube artwork with a high-quality real group photograph, if available.
- Check publication lists and external URLs; no live validation performed.
- Consider breaking the long People and PI sections into dedicated pages later.
- The Google Fonts stylesheet needs internet; local fallback fonts are specified.


## Version 3 layout changes
- Artwork moves to left of homepage hero on desktop; text on right. Mobile retains text first.
- Research section heading and paragraph centered, labels and keywords enlarged.
- Research themes use readable, two-column layouts with metadata beneath content, not right-aligned.
- Global content width reduced for better visual balance.

## Version 4 — cube-inspired colour update
- Stronger blue, teal, coral and ochre accents taken from the colour families visible in the original cube artwork.
- Cube shown at its original saturation (removed desaturation filter and multiply blending).
- Blue-grey feature background, pale blue-grey editorial sections, warmer white paper.
- Higher-contrast labels and research keywords; original v3 centring, proportions and type sizes retained.
- No gradients; accents are distributed, not applied to every element.


## Version 5 updates
- Replaced seven portraits using the supplied photographs (original names preserved for stable links).
- Added the 4 November 2026 published Journal of Molecular Evolution paper on the homepage and corrected the CV entry from “In press” to published with DOI.
- Fixed CV career-section layout: full-width paragraphs and timelines, rather than the homepage publication grid.
- More saturated colour-block backgrounds informed by the CBBIO cube; no gradients.

Version 8: added user-supplied FANTASIA scientific illustration to the featured resource card on the homepage.

Version 9: Moved the collaborative research statement from the detached note above People to the Research section introduction, with distinct editorial emphasis.

## Version 10 — CV overview layout
- Replaced uneven side-by-side overview/highlights with a full-width profile introduction and a two-column editorial highlights list.
- Enlarged the portrait, widened the biography, and removed the empty left-column area.
- On narrow screens, highlights become a single column; all existing content remains unchanged.

## Version 11 — new style
- New stylesheet written from scratch (replaces the stacked v1–v10 overrides).
- Palette taken from the reference theme: indigo #53517e, mauve #a97c95, teal #6cb6bb, coral #da7b77, ochre #eaae6f, lilac #e6d2e8, cream #fffbf4. Body text uses darker derivatives for readability.
- Typography: DM Sans 800 headings, Golos Text for labels, nav and buttons (Newsreader removed).
- Pill buttons, asymmetric rounded corners, indigo→mauve hero gradient, indigo tools block, indigo→coral contact block, indigo footer.
- Added a Research / Team / Publications colour-tile row below the hero, plus "Send email" and "Find us on Bluesky" contact buttons and a multi-column footer with "Go to top".
- All content is unchanged. The CV page shares the new style: pill section nav, timeline dots and collapsible publication groups.

## Version 11b — contrast and type-size pass (same palette)
- Deeper shades of teal / coral / ochre used wherever white or small text sits on them (tiles fade from pastel to deep, buttons, numbered circles); hero gradient ends in a deeper mauve; links darkened to #2f7479. All text pairs now ≥ 4.5:1 (large headings ≥ 3:1).
- Smaller titles enlarged: research cards, publication titles, people names, panel and sidebar headings, CV publication groups, labels and list text (about +1–3px).
