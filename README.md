# Enfolded landing page

Public introduction to [Enfolded](https://github.com/mark-weeks/hello-nested-worlds-adventure), the open-source nested-scale world.

GitHub Pages publishes [`index.html`](index.html) from this repository. That file has no front matter, so Jekyll copies it unchanged and the page bypasses the theme. The page’s `<head>` holds the title and description. The favicon, touch icons, and `og-image.png` sit at the site root, and the head links them.

GitHub Pages applies its default Primer theme when this repository does not set one, and the Pages build includes that theme’s assets. `index.html` does not use them. The page file has no JavaScript, no tracker, and no external font.

[`_config.yml`](_config.yml) excludes this README from the site build, and it excludes `CNAME` the way the Pages defaults do. Add a `CNAME` file when `enfolded.world` should point here, and keep `CNAME` in that exclude list.

The public page describes invitation-only testing on a temporary world. Check the [game README](https://github.com/mark-weeks/hello-nested-worlds-adventure#where-things-stand) before changing access or launch claims.

The spiral SVG and ICO come from [Enfolded #241](https://github.com/mark-weeks/hello-nested-worlds-adventure/pull/241). The PNG icons are renders of the same SVG.

The eleven illustrations in [`media/scales/`](media/scales/) follow one path through the staging world (seed 382), from Elder Reed Cosmos to Cedar Anchor Quark. Each 768 × 512 WebP preview links to its 1536 × 1024 JPEG from staging. When refreshing a scene, wait for the generated image to finish, verify its place in the path and update both files and the alt text. Keep invitations, play links and credentials out of the site.

The full gameplay screenshot in [`quiet-salt-anchorage.webp`](media/quiet-salt-anchorage.webp) shows the staging game with Act open. Before capturing, wait until the scene credits say “AI-generated background for this place.” Verify the planet matches the gallery and the passages and controls are visible. Check for private details before publishing.

The map, Puzzle and Act close-ups and `constellation.png` come from a disposable local world (seed 382). The Puzzle and constellation screenshots show [Enfolded #244](https://github.com/mark-weeks/hello-nested-worlds-adventure/pull/244). The first shows the region before either room was solved. The second shows Progress and credit in Broken Ember Gallery after the two test travelers solved different rooms. The region’s danger level fell from 7 to 6 to 5. The Speak close-up comes from the portrait trailer. The original 40-second trailer has landscape and portrait versions. Native video controls and a media query handle playback without scripts.

To check the page locally, run `python3 -m http.server 8000 --bind 127.0.0.1` from the repository root and visit http://127.0.0.1:8000/. Reload at phone and desktop widths to check the video sources, expand the transcript, and open the map and each screenshot at full size. Check that all eleven scales appear in order, grouped into rows of four, three and four on desktop and two columns on phones, with the planet spanning both columns.
