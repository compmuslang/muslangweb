# CompMusLang website

A responsive, dependency-free group website for CompMusLang at NIT Calicut.

## Preview

Open `index.html` in a browser, or serve this directory with any static web server.

## Deployment

The GitHub Actions workflow in `.github/workflows/deploy.yml` publishes the root static site to GitHub Pages when changes are pushed to `main`. Enable GitHub Pages with **GitHub Actions** as the build and deployment source in the repository's Pages settings. The published URL is shown in the `github-pages` deployment environment after the workflow succeeds.

## Updating people and portraits

The supplied resume identified student names and project topics, but did not include named collaborators, intern names, or collaborator portraits. The site deliberately avoids inventing these details. When approved photos are available, add them as local assets and update the people cards in `index.html` with descriptive `alt` text.
