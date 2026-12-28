Recce Planner: hosting notes
============================

Files
  index.html            the whole app (HTML, CSS and JavaScript in one file)
  manifest.webmanifest  lets people install it to their home screen
  sw.js                 service worker: the app keeps working offline after the first visit
  icon.svg, icon-192.png, icon-512.png

To host
  Upload the whole folder to any static host (Netlify, GitHub Pages, Cloudflare Pages,
  your own web server). There is no build step and no server code.
  It can sit in the site root or in a subfolder: all paths are relative.

Requirements
  - Serve it over HTTPS. Installing to the home screen and offline mode need HTTPS
    (http://localhost also works for testing).
  - Opening index.html straight from disk works too, but without offline/install.

Things to know
  - Lists, the stage library and folders are saved in each visitor's own browser
    (localStorage). Nothing is sent to a server.
  - Fonts load from Google Fonts and the PDF export uses jsPDF from cdnjs. Both are
    cached by the service worker after the first visit, so the app works offline later.
    If you want zero third-party requests, download those two files, put them in this
    folder and change the two URLs in index.html and sw.js.
  - When you change index.html, bump VERSION at the top of sw.js (for example to
    "recce-v2") so returning visitors get the new version.
