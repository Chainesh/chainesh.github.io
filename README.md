# chainesh.github.io

My personal research website: one static page, no build step.
GitHub Pages serves the files exactly as they are in this folder.

```
index.html           the whole site: bio, publications, updates, education, contact
assets/site.css      all styling (colours are at the top, under :root)
assets/favicon.svg   browser tab icon
assets/img/          photo (prof_pic.jpg) and any paper figures you add
assets/pdf/cv.pdf    CV linked from the page
.nojekyll            tells GitHub Pages to serve the files as they are
```

## Preview
Double-click `index.html` to open it in your browser. What you see is what goes online.

## Common edits (all in index.html)
- **New paper:** copy one `<article class="pub">…</article>` block, paste it at the top of the
  Publications list, and edit the venue, title, authors, summary and links.
- **Paper figure instead of the venue tile:** save the image as `assets/img/NAME.jpg`, then inside
  that paper's `<a class="tile" …>` link add `<img src="assets/img/NAME.jpg" alt="short description">`.
- **New update:** add a `<li>` at the top of the Updates list. Move the oldest one down into
  "Earlier updates" so four stay visible.
- **New CV:** replace `assets/pdf/cv.pdf`.

## Publish
```bash
git add -A
git commit -m "Update site"
git push
```
The change is live about a minute later. Press Cmd + Shift + R to skip the cached copy.

GitHub Pages setting: Settings → Pages → Deploy from a branch → `main` / `(root)`.
