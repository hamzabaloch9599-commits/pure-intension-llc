PURE INTENTIONS INC. WEBSITE  -  HOW TO EDIT
============================================

Open index.html in a browser to view the site.

FOLDER MAP
  index.html          Page frame (header, footer, loader)
  css/style.css       Colors, fonts, layout
  js/config.js        <<< EDIT THIS: email, phone, address, videos
  js/main.js          Page text and sections (Home, Services, About, Contact ...)
  js/images.js        List of photo files used by the pages
  assets/images/      All photos and logos (replace a file, keep the same name)
  assets/videos/      Your videos

COMMON JOBS
  Change phone / email / address  ->  js/config.js (top section). One change updates every page.
  Change the home background video ->  copy new video to assets/videos/, then set homeVideo in js/config.js.
  Add trucking videos              ->  copy to assets/videos/, add a line in "videos" in js/config.js.
  Change a photo                   ->  replace the file in assets/images/ with the same name.
  Change page wording              ->  js/main.js (search for the text, edit, save).

TIPS
  - Keep videos small (under ~10 MB, MP4 / H.264) so the site loads fast.
  - After editing, save and refresh the browser (Ctrl+F5).
