# Maintaining this repo

## Add a talk
1. Copy `_template/` to `sessions/YYYY-MM-event-topic/`.
2. Edit `index.md`.
3. Put the PDF in the same folder. Name it `slides.pdf`.
4. Add one row to the table in `README.md`. Newest talk first.
5. Commit and run `git push`. GitHub Pages rebuilds the site.

## Stats
- Views and downloads come from GoatCounter (`ninacheng222`).
- A click on "Download PDF" counts as one download.
- To skip your own visits, run `localStorage.skipgc = 't'` in the browser console.

## Preview locally
```
bundle install
bundle exec jekyll serve --baseurl /talks
```
