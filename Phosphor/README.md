# Phosphor

Steam as an old terminal, for Omnivapor 0.10 or newer: monospace, lines instead of surfaces and one glowing color on black.

Options: color (green, amber or ice) and scanlines across the Steam window.

- `values.css` derives all shades from one hue and its saturation, `color-*.css` only change these two.
- Font: JetBrains Mono (SIL Open Font License, see `LICENSE-JetBrainsMono.txt`).
- `library.css`, `dialogs.css`, `friends.css` and `bigpicture.css` are for the client, `store.css`, `community.css` and `web-common.css` for store and community pages. Checkout and sign-in stay unchanged.
- `@import "omnivapor:recolored"` inserts Steam's own color rules in neutral shades. Omnivapor makes them on your PC from your installed Steam, the theme contains no files from Steam.
