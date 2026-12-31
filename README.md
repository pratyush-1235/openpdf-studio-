# OpenPDF Studio

A browser-based PDF toolkit built as a single HTML page. It provides common document operations without requiring an account or a server-side upload workflow.

## Features

- Merge multiple PDF files and arrange their order.
- Split a PDF by page range or into individual pages.
- Rotate PDF pages.
- Reorder and remove pages.
- Convert images into a PDF.
- Add page numbers.
- Add text watermarks.

## Run locally

1. Clone the repository:
   ```bash
   git clone https://github.com/pratyush-1235/openpdf-studio-.git
   cd openpdf-studio-
   ```
2. Open `openpdf-studio.html` in a modern browser.

No package installation or build step is required. The page loads PDF.js, pdf-lib, and JSZip from public CDNs, so an internet connection is needed to load those libraries unless the browser has cached them.

## Privacy notes

PDF processing is implemented in the browser; the application does not include an application server for uploading documents. The page does load third-party JavaScript libraries and web fonts from CDNs. For sensitive documents, review those dependencies and use a trusted browser environment.

## Technology

- HTML, CSS, and vanilla JavaScript
- [pdf-lib](https://pdf-lib.js.org/)
- [PDF.js](https://mozilla.github.io/pdf.js/)
- [JSZip](https://stuk.github.io/jszip/)

## Limitations

This is a client-side utility, not a full PDF editor. Complex forms, digital signatures, OCR, and advanced document-layout editing are outside its current scope.

## License

No explicit license file is currently included. All rights remain with the repository owner unless a license is added.
