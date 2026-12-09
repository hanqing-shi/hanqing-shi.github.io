# hanqing-shi.github.io

Personal site built with Jekyll and a vendored copy of the
[no-style-please](https://github.com/riggraz/no-style-please) theme (MIT).

## Run locally

    bundle install
    bundle exec jekyll serve

## Writing content

- Projects: `_projects/*.md` (`category`: robotics / research / coursework, `importance` sets order)
- Notes: `_posts/YYYY-MM-DD-title.md`
- Math: `$inline$` and `$$display$$` (MathJax). Add `math: false` to front matter to skip loading it.
- Picture: `{% include figure.liquid path="assets/img/x.png" title="alt text" %}`
- Video: `{% include video.liquid path="assets/video/x.mp4" controls=true autoplay=true %}`
  (autoplay videos are muted and looped, because browsers block unmuted autoplay)
- Side by side: wrap items in `<div class="media-row"><div class="media-col">…</div></div>`
- Home page and contact list: `index.md`; project list: `projects.md`; notes list: `notes.md`

Push to `main` and the GitHub Action builds and deploys to the `gh-pages` branch.
