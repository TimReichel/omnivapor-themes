# Themes for Omnivapor

Themes for the Steam client. You need [Omnivapor](https://github.com/TimReichel/omnivapor), which loads them into Steam on Windows. The themes contain no files from Steam.

| Theme | Look | Needs |
| --- | --- | --- |
| [Randlos](Randlos) | Dark and calm: near-black surfaces without a blue tint, one continuous background, the game art provides the color. Covers library, Big Picture, store and community. | Omnivapor 0.10 |

## Install
1. Download the theme's zip file from the [releases](../../releases).
2. Unpack it into `%APPDATA%\Omnivapor\themes`, so that `themes\Randlos\skin.json` exists, for example.
3. Click "Reload" in the Omnivapor window, choose the theme and tick "Apply theme".

## Add or release a theme
Every folder with a `skin.json` is a theme. To release a new version, raise `version` in its `skin.json` and bring it to `main`. GitHub then packs and releases it.

## License
MIT, see [LICENSE](LICENSE). Fonts have licenses of their own, which are in the theme's folder.

The themes are not affiliated with or supported by Valve. Steam is a trademark of Valve Corporation.
