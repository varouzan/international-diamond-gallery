# International Diamond — the website's gallery

The pieces and photos the gallery on the International Diamond website shows. The website builds its gallery from this repo, and every push to `main` rebuilds it.

Changes are made in the gallery editor, which commits here. A change that breaks the format fails the website's build, and the website keeps the gallery it had.

## Format

- `gallery.json` lists the pieces in the order the website shows them. Each piece has:
  - `id`: lower-case letters, digits and hyphens, once in the file;
  - `kinds`: one or more of `Rings`, `Earrings`, `Necklaces`, `Bracelets`;
  - `caption`: `en` (English) and `el` (Greek), each optional. A missing caption shows nothing in that language;
  - `photos`: one or more, in order, each a `file` under `photos/`, with an optional `crop` (a CSS `object-position`, such as `50% 40%`);
  - `shape`: optional, the tile's aspect ratio (such as `4 / 5`). Without it, the tile takes its first photo's shape.
- `photos/` holds the photos: JPEG files of at most 1,600 px on their long side.
