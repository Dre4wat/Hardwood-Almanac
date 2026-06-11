THE HARDWOOD ALMANAC — iPhone Home Screen version
=================================================

These files turn the game into a full-screen app on your iPhone, with its
own icon, that works offline — no Mac, no App Store. You just need to put
them online once. The free way is GitHub Pages:

1. Make a free account at github.com (skip if you have one).

2. Create a repository: click + (top right) -> "New repository".
   - Name it:  hardwood-almanac
   - Choose "Public", then "Create repository".

3. Upload these files:
   - On the new repo page, click "uploading an existing file".
   - Drag in ALL of these (the files themselves, not a folder):
        index.html, manifest.webmanifest, sw.js,
        icon-180.png, icon-192.png, icon-512.png
   - Click "Commit changes".

4. Turn on Pages:
   - Repo "Settings" -> "Pages" (left menu).
   - Under "Source" pick "Deploy from a branch".
   - Branch: "main",  folder: "/ (root)" -> "Save".
   - Wait ~1 minute. The page shows your address, like:
        https://YOURNAME.github.io/hardwood-almanac/

5. On your iPhone, open that address in SAFARI (must be Safari).
   - Tap the Share button (square with an up arrow).
   - Scroll down -> "Add to Home Screen" -> "Add".

6. Tap the new "Hardwood" icon on your Home Screen. It opens full-screen.
   After opening it once, it works with no internet (player photos need a
   connection; offline they show a silhouette).

To update the game later, just re-upload a new index.html to the repo.
