# Junteng Liu — Academic Homepage

Personal academic homepage built from the [Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template.

## Pages

- **About** (`_pages/about.md`) — personal details, research interests, academic background, research experience, skills, publications and contact information.
- **Publications** (`_pages/publications.html`) — publication list generated from the `_publications` collection.
- **CV** (`_pages/cv.md`) — education, research experience, skills, publications, honors and contact information.

## Site configuration

Site identity and author/contact details are configured in `_config.yml`; header links are configured in `_data/navigation.yml`.

## Publishing

`.github/workflows/jekyll.yml` builds the site with Jekyll, checks the generated about/publications/CV pages, and uploads the GitHub Pages artifact. When GitHub Pages is enabled for this repository (repository **Settings → Pages → Build and deployment → GitHub Actions**), the same workflow deploys the artifact automatically.
