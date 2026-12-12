# ICERM Showcase

## Goal and scope
A public, extensible personal gallery for John Bowers (James Madison University), linking projects made during the ICERM Coding Workshop 2026. Initial cards are ModCube and Stacks, each with an actual screenshot, short description, mathematical topic tags and a whole-card Play link. Source repositories remain linked in README; the page footer links to gallery source. Includes a link to the workshop-wide gallery.

## Architecture
Plain static HTML/CSS; no framework, build, JavaScript, external fonts or runtime dependencies. `index.html` contains editable anchor cards. `style.css` preserves the compact auto-fill grid (see sizing note below), keyboard focus styling and reduced-motion support. `assets/modcube.jpg` (720×540) and `assets/stacks.jpg` (720×531) are actual Canvas-renderer captures of the updated games from a Node Canvas harness, made 2026-12-12. They are not browser screenshots or generated artwork. ModCube shows size 3, modulus 4; Stacks shows size 4. `assets/icon.svg` is a simple original cube favicon. Images use contain sizing. `README.md` documents adding a card and Pages setup. `.nojekyll` enables ordinary static serving.

## Links
- Repo: https://github.com/johncbowers/ICERM-showcase
- Intended gallery: https://johncbowers.github.io/ICERM-showcase/
- ModCube play/source: https://johncbowers.github.io/ModCube/ and https://github.com/johncbowers/ModCube
- Stacks play/source: https://johncbowers.github.io/stacks-game/ and https://github.com/johncbowers/stacks-game
- Workshop: https://abramsaaron.github.io/ICERM-Coding-Workshop-2026/

## Development and verification
Completed compact gallery, responsive CSS, previews, README/handoff. Current revision updates the descriptions and actual renderer captures for larger boards and selectable moduli without changing card sizing. Local link/asset/image-dimension checks pass. Desktop renderer images were visually inspected. Full-browser QA of this revision remains outstanding; source checks and Canvas captures do not establish DOM layout or touch behavior.

Earlier gallery versions are already live. Current source publication was attempted but is blocked: this cloud workspace has no GitHub credentials and the browser is signed out. Latest changes are committed locally and included in a recovery patch bundle. Push commits and verify Pages before reporting these updates live.

No mathematical algorithms are implemented here; descriptions accurately summarize the linked games. Screenshots show representative states, not solver proofs. Game source remains in its original repositories.

## Run and deploy
Open `index.html` directly; no installation needed. Publish files at the root of `johncbowers/ICERM-showcase` and use GitHub Pages from `main`, root. The expected URL is only live after Pages setup/deployment succeeds; verify it before claiming publication. Add projects by duplicating an anchor card, replacing all content/links and adding a screenshot; see README.

## Outstanding
Add further workshop projects as requested. Check the new previews and links on the live gallery after this revision deploys. No forms, analytics, search/filter, or embedded games are included; this is a concise launch point for playing the projects.

## Presentation revision
Simplified to follow the compact card approach at https://pervezali1.github.io/ICERM/ : small attribution line, modest title, screenshot cards with one-sentence descriptions/topic tags/Play text, and two quiet footer links. Removed the separate masthead, large slogan, expository lead, section introduction, card numbers and duplicate action rows. Entire cards are keyboard-focusable links; images remain actual screenshots with contain sizing. No JavaScript. Desktop presentation was visually inspected on the live deployed page after the compact-card correction; both cards measure about 317px wide, matching the reference. Physical-phone verification remains outstanding.

## Compact card sizing
Use auto-fill, not auto-fit, for the 300px-minimum grid columns. At the 1040px page maximum (992px content width), this retains three ~317px column slots even when only two games exist. Auto-fit previously collapsed the empty slot and stretched two cards to ~486px, unlike the reference gallery. On narrower screens the grid naturally uses two or one column.

Stylesheet link uses a version query to prevent an older auto-fit layout from persisting in browser caches. Live desktop screenshot confirmed the three-slot grid with two compact cards.
