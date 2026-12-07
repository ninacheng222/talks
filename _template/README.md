# How to add a talk

1. Copy this folder to `sessions/YYYY-MM-DD-event-topic/`.
2. Rename nothing. Keep `index.md`.
3. Edit `index.md`.
4. Put the PDF in the same folder. Name it `slides.pdf`.
5. Delete this `README.md` from the new folder.
6. Add one row to the table in the root `README.md`. Newest talk first.
7. Commit and run `git push`. GitHub Pages rebuilds the site.

## Stats
- Views and downloads come from GoatCounter (`ninacheng222`).
- A click on "Download PDF" counts as one download.
- To skip your own visits, run `localStorage.skipgc = 't'` in the browser console.

## Preview locally
Use Ruby 3.3 as the default Ruby. Ruby 4.x cannot build the `github-pages` gem.
```
brew install ruby@3.3                          # first time only
bundle install                                 # first time only
bundle exec jekyll serve --baseurl /talks
```
Open http://127.0.0.1:4000/talks/
