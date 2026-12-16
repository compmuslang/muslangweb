# CompMusLang website

A responsive, dependency-free group website for CompMusLang at NIT Calicut.

## Pages

- `index.html` — group overview, people and Joe Cheri Ross's profile and publications
- `music-information-retrieval.html` — Music Information Retrieval
- `multimodal-language.html` — Multimodal Language Processing
- `computational-psychology.html` — Computational Psychology

## Preview

Open `index.html` in a browser, or serve this directory with any static web server.

## Deployment

The GitHub Actions workflow in `.github/workflows/static.yml` publishes the root static site to GitHub Pages when changes are pushed to `main`. The published URL is shown in the `github-pages` deployment environment after the workflow succeeds.

## Updating people and portraits

The supplied resume identified student names and project topics, but did not include named collaborators, intern names, or collaborator portraits. The site deliberately avoids inventing these details. When approved photos are available, add them as local assets and update the people cards in `index.html` with descriptive `alt` text.
