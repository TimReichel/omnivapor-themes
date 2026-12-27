# Randlos

Dark Steam theme for Omnivapor 0.10 or newer. Colors and radii are at the top of `library.css` and `bigpicture.css`.

Options: accent color (eight fixed colors, white or a hue of your own with a slider), compact mode, wide headings.

- `@import "omnivapor:recolored"` inserts Steam's own color rules with blue-grey surfaces neutral and darker. Omnivapor makes them on your PC from your installed Steam, the theme contains no files from Steam.
- `accent.css` derives all shades from one hue, `color-*.css` only set the hue. Without an accent color, Steam's blue applies. Online status and positive reviews keep their blue.
- `compact.css` reduces spacing in the library.
- `store.css`, `community.css` and `web-common.css` are for store and community pages. Checkout and sign-in stay unchanged.
- `formerly` in `skin.json` names the German options of version 1.2, so that saved choices still apply.
- Font: Archivo (SIL Open Font License, see `LICENSE-Archivo.txt`).
