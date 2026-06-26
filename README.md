# Rekt Receipt

Turn any trade into a screenshot. A thermal receipt style card generator for liquidations and wins, built for [Rekt](https://x.com/getrektapp).

Fill in a trade, generate the receipt, download the PNG, and post it tagging **@getrektapp**.

## Live demo

Deploy your own in one click (no build step, it is a single static file):

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/muammeryldrm42/rekt-receipt)

## Features

- REKT mode (liquidation, red) and WIN mode (payout, green)
- Editable pair, direction, leverage, entry, liq or exit price, size, trader handle, and amount
- Built in dark humor verdict lines, plus a free text field for your own
- Randomized order number and barcode so every receipt looks unique
- One click Download PNG at 3x resolution
- Share on X button with the caption and @getrektapp tag prefilled

## How to use

1. Open the page.
2. Pick REKT or WIN and enter your real trade numbers.
3. Click Download PNG.
4. Click Share on X, then attach the PNG you just downloaded.

## Deploy manually

This is a single `index.html` with zero dependencies and no build.

- Vercel: import the repo, framework preset "Other", no build command, output directory is the root.
- GitHub Pages: enable Pages on the `main` branch root.
- Netlify: drag the folder into the dashboard.

## Stack

Plain HTML, CSS, and JavaScript. Uses html2canvas (CDN) for PNG export and Google Fonts for type. Nothing else.

## License

MIT. Do whatever, get rekt responsibly.
