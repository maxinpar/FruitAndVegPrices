# Fruit & Veg Price Tracker

A phone web app for tracking supermarket fruit and vegetable prices over time, to learn what's in season and when it's cheapest.

Snap a photo of a price tag, the app reads it with on-device OCR, and the price is logged to a Google Sheet.

## What it does

- **Scan.** Opens the phone camera, photographs the shelf price tag and reads it with OCR. It pulls out the price, the unit (per kg, each, bunch, punnet, bag) and fuzzy-matches the product name against a known product list. Anything it can't read can be entered by hand.
- **History.** Every logged price, filterable by product and store.
- **In season.** Groups prices by product and month and highlights what's cheap right now, so seasonal patterns build up as you keep scanning.
- **Installable.** A web app manifest lets it be added to the home screen and run full-screen like a native app.

## How it works

```
Phone camera ──► Tesseract.js OCR (in the browser) ──► index.html ──► Google Apps Script web app ──► Google Sheet
```

- A single static `index.html`, no build step or framework.
- OCR runs entirely in the browser with [Tesseract.js](https://tesseract.projectnaptha.com/), so no images leave the phone.
- Storage is a Google Sheet behind a small Google Apps Script endpoint (`getProducts` to read, POST to add a price). The script URL and default store are set in the app's settings.

## Run it

Serve the folder over HTTPS (the camera needs a secure context), for example with GitHub Pages, then open it on your phone and paste your Apps Script URL into Settings.

For local testing:

```sh
python3 -m http.server 8000
```
