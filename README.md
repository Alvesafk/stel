# Stel

A Latin subset of [Libron](https://github.com/nicoverbruggen/libron) 0.32, made for the web.

Each style is about 35% smaller than the original WOFF2, covering Basic Latin, Latin-1, most of Latin Extended-A and common punctuation.

## Styles

| File | Weight | Style |
| --- | --- | --- |
| `Stel-Regular.woff2` | 400 | normal |
| `Stel-Italic.woff2` | 400 | italic |
| `Stel-Bold.woff2` | 700 | normal |
| `Stel-BoldItalic.woff2` | 700 | italic |

## Usage

```css
@font-face {
	font-family: "Stel";
	src: url("./fonts/Stel-Regular.woff2") format("woff2");
	font-weight: 400;
	font-style: normal;
	font-display: swap;
}
```

Repeat for the other styles, changing the file, weight and style.

## Credits

Stel is a modified version of Libron, by Nico Verbruggen, which is based on [Readerly](https://github.com/nicoverbruggen/readerly) and [Newsreader](https://github.com/productiontype/Newsreader). It is not affiliated with or endorsed by their authors.

## License

[SIL Open Font License 1.1](OFL.txt).
