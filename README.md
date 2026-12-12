# John Bowers · ICERM Showcase

A small gallery of mathematical games made during the ICERM Coding Workshop 2026.

| ModCube | Stacks |
| --- | --- |
| [![ModCube screenshot](assets/modcube.jpg)](https://johncbowers.github.io/ModCube/) | [![Stacks screenshot](assets/stacks.jpg)](https://johncbowers.github.io/stacks-game/) |
| Twist cube layers and explore arithmetic modulo 2–5. | Match a stepped pile through constrained cube transfers. |
| [Play ModCube](https://johncbowers.github.io/ModCube/) · [Source](https://github.com/johncbowers/ModCube) | [Play Stacks](https://johncbowers.github.io/stacks-game/) · [Source](https://github.com/johncbowers/stacks-game) |

## Publish

The repository root contains the complete static website. There is no build step or JavaScript dependency. Enable **Settings → Pages → Deploy from a branch → main → /(root)**.

Expected live address: https://johncbowers.github.io/ICERM-showcase/

Workshop gallery: https://abramsaaron.github.io/ICERM-Coding-Workshop-2026/

## Add another project

1. Add a screenshot to `assets/` using a lowercase filename without spaces.
2. Copy one `<a class="card">` block in `index.html` and paste it inside `.apps`.
3. Update the screenshot filename, actual image dimensions, alt text, title (and its matching aria-labelledby ID), description, topic tags and game link. Add its source link to this README if useful.
4. Commit and push. Pages republishes from `main` after it has been enabled.

Use actual screenshots rather than mock artwork. Current JPEG previews show the updated games' actual Canvas renderers, captured in a Node Canvas harness on December 12, 2026 (3×3 ModCube, modulus 4; 4×4 Stacks). They are renderer captures, not full-browser screenshots. The preview images and CSS are stored locally, so visitors load no external assets or tracking scripts. Game links take visitors to their individual deployed sites.

## Files and checks

- `index.html`: semantic gallery markup and project entries.
- `style.css`: compact responsive card grid, whole-card Play links, focus states and reduced-motion support.
- `assets/`: game screenshots and small SVG favicon.
- `PROJECT.md`: persistent context and verification status.
- `.nojekyll`: serve as plain static files on GitHub Pages.

Open `index.html` directly to preview locally. Check both Play links, source links, image loading, keyboard focus and phone layout before sharing.

Current size/modulus updates are committed locally but publication is blocked by missing GitHub credentials in the development workspace. Existing live pages still show the previously published versions until the updates are pushed.
