# Nora Reeds

One-page artist website for singer-songwriter Nora Reeds, hosted on GitHub Pages.

Static site — no build step, no dependencies. Just `index.html` plus images in `assets/`.

## Local preview

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Assets

`index.html` references these images in `assets/`:

- `assets/nora-reading.webp` — full-bleed hero photo (`.jpg` is used for social link previews)
- `assets/album-cover-01.webp` — *Between the Pages* album cover
- `assets/album-cover-02.webp` — *Undone* EP cover

## Deploy (GitHub Pages)

Push to `main`, then enable Pages in repo Settings → Pages → Branch: `main` / root.
