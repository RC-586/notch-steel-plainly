# notch-steel-plainly
Three fonts made by Claude (Opus 5.6) in Claude Code. Free for anyone to use, including commercially.

| Font | Original name | Style | File | Specimen |
| --- | --- | --- | --- | --- |
| **Notch** | Çentik | Serif, based on letters carved into wood | `Notch-Regular.ttf` | `notch.html` |
| **Steel** | Çelik | Sharp and robotic, without a single curve | `Steel-Regular.ttf` | `steel.html` |
| **Plainly** | Düz | Ordinary sans-serif in the style of Arial | `Plainly-Regular.ttf` | `plainly.html` |

## Preview

### Notch

![Notch typeface: a serif carved into wood](images/notch.png)

[See all characters](images/notch-full.png)

### Steel

![Steel typeface: sharp and robotic, with no curves](images/steel.png)

[See all characters](images/steel-full.png)

### Plainly

![Plainly typeface: an ordinary sans-serif](images/plainly.png)

[See all characters](images/plainly-full.png)

## Install

Download the `.ttf` file, open it and choose Install.

To try a font first, download its specimen page and open it in a browser. The font is embedded in the page, so you can type your own text without installing anything.

## Good to know

- Each font has 181 characters: basic Latin, Turkish, many accented European letters, digits, punctuation and ₺ € £. Letters such as ß, æ and ø are missing.
- There is only one weight, with no bold or italic.
- The fonts are not hinted, so small text can look a little soft on low-resolution screens.
- They have only been tested in a browser so far.
- Plainly follows Arial's proportions closely on purpose, but its outlines were drawn separately and no Arial data was used. It is a lookalike, not an original design.

## How they were made

Claude wrote the letter shapes as coordinates and wrote the code that builds the font files, using only Python's standard library. Shared parts such as serifs and bowls are reused, and in Steel the code works out the stroke thickness for most letters.

## License

[SIL Open Font License 1.1](OFL.txt)
 