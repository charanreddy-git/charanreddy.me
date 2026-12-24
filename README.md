# Charan Reddy's Portfolio

Personal portfolio site — one static HTML file with inline CSS, plus an `images` folder. No framework, no bundler, no build step.

## Usage

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server
```

## Adding a project

1. Save a picture of one part of the project in `images/` as WebP, about 1200 pixels wide. The page centres it on a grey tile.
2. In `index.html`, copy one `<li class="card">` block into the Projects or Freelance list.
3. Change the picture, its `width`, `height` and `alt`, the text and the links. The first link also covers the picture.

For a tall picture, add `class="tall"` to the `<img>`. It then starts near the top of the tile and runs off the bottom.
