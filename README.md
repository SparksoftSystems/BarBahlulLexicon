# Bar Bahlul Lexicon

An interactive, browser-based exploration of the Aramaic dialects and regional usages documented in Hasan bar Bahlul's *Lexicon Syriacum*, based on Rubens Duval's 1888-1901 edition.

## Project pages

- [`index.html`](index.html) - Interactive cartographic and philological dossier covering the sixteen Aramaic dialects identified in Duval's introduction.
- [`The_Lexicon_of_Bar_Bahlul.html`](The_Lexicon_of_Bar_Bahlul.html) - English and Syriac presentation of Duval's prefaces and philological discussion.

## Features

- Interactive historical region map
- Searchable dialect catalog
- Dialect detail inspector
- Regional and linguistic comparison chart
- Syriac text with Idiqlat and Noto Sans Syriac font support
- Dynamic copyright year

## Running locally

Open `index.html` directly in a modern browser.

For a more consistent local web-server experience, run:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000/index.html`.

## Deployment

The project is deployed as a static site from this repository. GitHub Pages can serve `index.html` from the `main` branch.

## Data and design sources

The interactive dossier draws on Rubens Duval's Latin introduction to Bar Bahlul's lexicon. Historical locations are approximate and are rendered with Natural Earth public-domain vector geometry.

## License

See [`LICENSE`](LICENSE).

## Project organization

- Makaru Institute for Modern Assyrian Language Technologies (MIMALT)
- An initiative of [Sparksoft Systems](https://sparksoftsystems.com)
