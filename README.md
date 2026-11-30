# alexrose13.github.io

Personal academic website of Alexander H. Rose, served by GitHub Pages at https://alexrose13.github.io.

Built on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template (MIT License, see `LICENSE`).

## Where things live

- `_config.yml`: site settings and sidebar links
- `_data/navigation.yml`: top menu
- `_pages/`: About (`about.md`), Research (`publications.html`), Talks, Teaching, CV (`cv.md`)
- `_publications/`, `_talks/`, `_teaching/`: one Markdown file per entry
- `images/profile.png`: sidebar photo
- `files/`: PDFs and other downloads, served at `/files/<name>`

## Preview locally (macOS)

```bash
brew install ruby node
export PATH="/opt/homebrew/opt/ruby/bin:$PATH"
bundle config set --local path vendor/bundle
bundle install
npm install && npm run build:js
bundle exec jekyll serve -l -H localhost   # http://localhost:4000
```

Pushing to `main` deploys the site through `.github/workflows/jekyll.yml`.
