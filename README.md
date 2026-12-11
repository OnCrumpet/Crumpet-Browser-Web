# Crumpet-Browser-Web

The website for [Crumpet Browser](https://github.com/OnCrumpet/Crumpet-Browser), a web
browser for the TV.

Part of [Crumpet](https://github.com/OnCrumpet). Crumpet Browser was called Longboard until
0.4.0, and this repository moved here from `AndrewGBest/Longboard-Web`.

**Not what is served.** The website people see is the `site/` folder of
[Crumpet-Browser](https://github.com/OnCrumpet/Crumpet-Browser/tree/main/site), published
from there. This repository is an earlier copy of it, with no `main` branch and nothing
published from it; it is kept until its owner archives it.

Plain files, no build step, nothing loaded from anywhere else:

| File | What |
|---|---|
| `index.html` | The page |
| `styles.css` | How it looks |
| `main.js` | The download picker and the demonstration TV |
| `assets/icon.svg` | Crumpet Browser's icon, copied from the Crumpet Browser repository |

## Downloads

The download buttons point at Crumpet Browser's latest GitHub release. As written
in the HTML they use GitHub's `releases/latest/download/<file>` addresses for
the two AppImages, so they work with scripts turned off. With scripts on,
`main.js` asks GitHub's public API for the latest release once and fills in
the version, the sizes and the exact address of every package (AppImage,
Flatpak, tar.gz, for x86-64 and ARM64). It picks the processor from the
visitor's browser. If the request fails, the page keeps the addresses it
started with.

## Looking at it

```
python3 -m http.server 8000
```

then open http://localhost:8000.

## Publishing

`.github/workflows/pages.yml` publishes the repository to GitHub Pages on a
push to `main`, once Pages is set to "GitHub Actions" in the repository's
settings.
