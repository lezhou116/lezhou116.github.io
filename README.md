# Le Zhou — personal site

Static site for <https://lezhou1106.github.io>, served by GitHub Pages from the
repository root. No build step: open `index.html` directly, or run
`python3 -m http.server` and visit <http://localhost:8000>.

```
index.html            single page: about, news, publications, projects
assets/style.css      palette (#24476B, the same as the CV), light and dark
assets/LeZhou_CV.pdf  English CV
assets/LeZhou_CV_CN.pdf  Chinese CV
.nojekyll             keep Jekyll from reprocessing the files
```

To refresh the CVs after rebuilding the LaTeX sources:

```bash
cp ../LeZhou_EN/LeZhou_CV_EN.pdf assets/LeZhou_CV.pdf
cp ../LeZhou_CN/LeZhou_CV_CN.pdf assets/LeZhou_CV_CN.pdf
```
