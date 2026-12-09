# LaTeX to SVG

Turns LaTeX formulas into SVG images in the GFS Neohellenic math font.
Everything runs in the visitor's browser; nothing is uploaded or stored.

## Publish on GitHub Pages
1. Create a new **public** repository on GitHub.
2. Upload the *contents* of this folder (`index.html` must be at the top level).
3. In the repository: **Settings → Pages → Build and deployment → Deploy from a branch**,
   choose `main` and `/ (root)`, then **Save**.
4. After a minute or two the site is at `https://<your-name>.github.io/<repository>/`.

## Run locally
Opening `index.html` by double-click does not work (browsers block file loading).
In this folder run `python -m http.server`, then open http://localhost:8000.

## Differences from the XeLaTeX script
Formulas are typeset by Typst (via the mitex LaTeX converter), so:
- spacing can differ slightly;
- vertical lines in `array` column specs such as `{c|c}` are not drawn;
- custom macros and unusual packages may fail;
- file batches download as one `equations.zip`.

## Third-party parts
Typst through typst.ts 0.7.0 (Apache-2.0), mitex 0.2.7 (Apache-2.0), JSZip 3.10.2 (MIT),
GFS Neohellenic fonts (SIL Open Font License). See `licenses/`.
