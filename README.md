# Ringed website

A static, dependency-free landing page for Ringed. It uses the same monochrome
tokens, Roboto type, ring mark and spacing language as the Flutter app.

## Files

```
index.html                 the page
styles.css                 theme tokens, layout and responsive rules
script.js                  theme switch, menu, reveals, checksum copy, timer
favicon.svg                ring mark favicon
assets/
  fonts/                   Roboto Regular + Bold + license (bundled)
  shots/                   real screenshots from the Windows build
  og.png                   1200x630 social preview card
downloads/
  Ringed-Setup.exe         Windows installer (10.7 MB)
  Ringed-Windows-x64.zip   portable Windows build (12.6 MB)
  Ringed.apk               Android package (55.3 MB)
.github/workflows/pages.yml  build-free GitHub Pages deployment (optional)
```

## Preview locally

From this folder:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>. There is no build step.

## Publish to GitHub Pages

The page is plain HTML, so any static host works. For GitHub Pages:

1. Copy the **contents of this folder** to the root of an empty repository (keep
   the `downloads/` and `assets/` directories, `index.html`, and the `.nojekyll`
   file). From this folder:

   ```bash
   git init
   git add .
   git commit -m "Add Ringed website"
   git branch -M main
   git remote add origin &lt;your-repository-url&gt;
   git push -u origin main
   ```

   The APK is larger than the 25 MB browser-upload limit, so use `git` or
   GitHub Desktop rather than drag-and-drop.

2. Commit and push to `main`.
3. In the repository, open **Settings → Pages** and set **Source** to
   **GitHub Actions**. The included workflow deploys on every push to `main`.
   You can also choose **Deploy from a branch → main → / (root)** if you prefer
   not to use Actions.
4. The site appears at the Pages URL shown in that settings screen.

The first deploy can take a minute. If you use a custom domain later, add
absolute URLs for `og:image`, `robots.txt` and the JSON-LD `downloadUrl`
entries in `index.html`.

## Updating a release

1. Rebuild the app and copy the new `Ringed-Setup.exe`, `Ringed.apk` and portable
   zip into `downloads/`.
2. Update the version text and file sizes in `index.html`.
3. Recompute the checksums and replace the three values in the
   **SHA-256 checksums** block:

   ```powershell
   Get-FileHash downloads/Ringed-Setup.exe -Algorithm SHA256
   Get-FileHash downloads/Ringed-Windows-x64.zip -Algorithm SHA256
   Get-FileHash downloads/Ringed.apk -Algorithm SHA256
   ```

GitHub rejects individual files over 100 MB and recommends keeping repositories
small. The APK is 55.3 MB, so it fits, but if it grows, move the binaries to a
release asset and point the download links there instead.

The GitHub **web uploader** stops at 25 MB per file, so the APK cannot be
drag-and-dropped into the repository page. Use `git push` or GitHub Desktop for
the initial upload. After that, download hosting works normally.

## Theme notes

- Default is light, matching the editorial look; the toggle is remembered in
  `localStorage`.
- Light and dark share one token set; changing a colour only requires editing
  `:root` or `[data-theme="dark"]` in `styles.css`.
- Screenshots are dark because they come from the app's dark theme. The report
  and pairing panels are HTML/CSS illustrations using sample data, and are
  labelled as such.
