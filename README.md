# BarcodeGenius

Free, responsive barcode generator and scanner built with HTML, CSS and vanilla JavaScript.

## Features
- Generate Code 128, EAN-13, EAN-8, UPC-A, Code 39, ITF-14, ITF, Codabar, MSI and Pharmacode barcodes.
- Format validation, including retail check digits for EAN/UPC/ITF-14.
- Customize bar/background colors, bar width, height and human-readable text.
- Download SVG and high-resolution PNG.
- Scan with a camera or decode an uploaded image using ZXing Browser.
- English, Portuguese and Spanish interface; light and dark themes.
- Local-first processing; no account or application backend.

## Run locally
Open `index.html` through a local static server. Camera scanning requires a secure context (HTTPS or localhost) and user permission. Generation loads JsBarcode from a CDN; scanning loads ZXing Browser on demand.

## Deployment
Cloudflare Pages project: https://barcode-genius.pages.dev  
Build command: none. Output directory: repository root.

## Privacy
Entered values and selected images are processed in the browser. Third-party CDN requests are made to load the barcode libraries. See [Privacy Policy](privacy.html).

## Important
Generated graphics do not provide official GS1 product identifiers. Users are responsible for valid identifiers and real-world testing.

## Contact
albetinho2006@gmail.com
