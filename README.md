# Seunghyun Bae — personal website

Static site: plain HTML and CSS, no build step. Rebuilt from the earlier Webflow site.

```
index.html                    all page content
assets/style.css              all styles
assets/img/                   images
assets/CV_Seunghyun_Bae.pdf   CV linked from the header
.nojekyll                     tells GitHub Pages to serve the files as they are
```

## Edit

Open `index.html` and change the text. Each section is marked with a `<!-- ===== Name ===== -->` comment.
Search for `TODO` to find the items that still need content.

## Preview locally

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy with GitHub Pages

1. Create a repository on GitHub. Name it `<username>.github.io` to serve the site at `https://<username>.github.io/`.
2. Push this folder:
   ```sh
   git add -A
   git commit -m "Initial site"
   git remote add origin git@github.com:<username>/<username>.github.io.git
   git push -u origin main
   ```
3. On GitHub, open **Settings → Pages**, set **Source** to "Deploy from a branch", and select `main` and `/ (root)`.
