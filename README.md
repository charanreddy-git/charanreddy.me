# Charan Reddy's Portfolio

Personal portfolio site — one static HTML file with inline CSS, plus an `images` folder. No framework, no bundler, no build step.

## Usage

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server
```

## Adding a project

1. Take a screenshot of the whole website, 1280 by 747 pixels. Save it in `images/` as WebP, 960 by 560 pixels.
2. In `index.html`, copy one `<li class="card">` block into the Projects or Freelance list.
3. Change the picture, its `alt`, the text and the links. The first link also covers the picture.

The page cuts any other size to the same shape, from the top.

## Logo

- `images/charan-reddy.svg`: the name at the top of the page.
- `images/icon.svg`: the icon in the browser tab.
- `images/og.png`: the picture that apps show when someone shares the link, 1200 by 630 pixels.

Apps save that last picture by its address. After changing it, raise the number at the end of `og:image` in `index.html`, so they load the new one.
