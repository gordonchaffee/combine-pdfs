Combine PDFs and photos
=======================

A static web page that combines PDFs and photos into one PDF.
All processing happens in the visitor's browser; nothing is uploaded.

Hosting
- Upload every file in this folder to the same folder on your web server
  (for example yoursite.com/combine-pdfs/). No server code or database is needed.
- It must be served over http(s). Opening index.html straight from disk
  (file://) may block the thumbnail renderer in some browsers.
- Serve .js files with a JavaScript content type (any normal host does this).

Files
- index.html          the page
- pdf-lib.min.js      pdf-lib 1.17.1 (MIT licence) - combines the PDFs
- pdf.min.js,
  pdf.worker.min.js   PDF.js 3.11.174 (Apache 2.0 licence) - draws page thumbnails
- LICENSE-*.txt       licence notices for the two libraries; keep them with the files

Outside requests
- The only third-party request is the Libre Franklin font from Google Fonts.
  To avoid it, delete the three <link> lines for fonts.googleapis.com /
  fonts.gstatic.com in index.html; the page falls back to the system font.
