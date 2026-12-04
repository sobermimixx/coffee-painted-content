# Coffee Painted · content

Explore "By flavour" modules for the Coffee Painted app, read at launch from
`https://<pages-host>/coffee-painted-content/explore.json`. Edit and push: the app picks it up on its next launch, no new build.

- Order in `modules` = order on screen; delete a module to hide it.
- `families`: catalogue flavour families it shows (merged). `ids`: extra coffee ids.
- `ground`, `a`, `b`: theme swatch names (verdant, sun, guava, sky, plum, leaf, oat, cacao, papaya) or `#RRGGBB`.
- `motif`: a shape drawn in the app (citrus, caramel, stone_fruit, berry, other_fruit, cocoa, floral, nutty, tropical, honey, tea, dried_fruit, spice, fermented, roasted, green).
- `image`: `https://…/motifs/<name>.png` (transparent, square, ≥312 px) replaces the drawn shape.
- Bump `version` on every change. A file that does not parse is ignored; the app keeps the last good one.
