# Charan Reddy's Portfolio

Personal portfolio site — one static HTML file with inline CSS, plus an `images` folder. No framework, no bundler, no build step.

## Usage

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server
```

## Adding a project

1. Save a screenshot in `images/` as WebP, about 1200 pixels wide. Cards crop it from the top left corner.
2. In `index.html`, copy one `<li class="card">` block into the Projects or Freelance list.
3. Change the image, its `width`, `height` and `alt`, the text and the links. The link with `class="card-main"` also covers the whole card.
