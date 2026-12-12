# atlas-app

The public pages of Atlas, a personal notebook and assistant for one household.

- `index.html`: the homepage. Google's sign-in setup asks for it, and it can grow into the Atlas app's front door later.
- `privacy.html`: the privacy policy Google needs before the Atlas sign-in app can leave Testing.
- `changelog.html`: every product release (Atlas 1, Atlas 1.1…), newest first. Releases come in sets of big changes and enhancements; engine version numbers move underneath and get no entry of their own.

Served by GitHub Pages at https://dnarvadez-public.github.io/atlas-app/. Atlas's code lives in a private repo; nothing private belongs here.

## The brand (batch 93, 12 Dec 2026)

Every page links `css/atlas.css` (colours, type, the top bar and the footer) and keeps a small style
block of its own. The home page shows the Atlas Landscape (`img/landscape.svg`, copied from the
engine's `docs/landscape/landscape.svg`; redraw there, then copy). Story pictures are WebP, 1,200 px
wide (about 1 MB in all, from 3.8 MB). Google's sign-in check needs the two sentences about Google
sign-in and the privacy link on the home page: they are in its footer.
