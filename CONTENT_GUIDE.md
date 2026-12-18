# Adding content to the site

Every push to `main` rebuilds and deploys https://agussomacal.github.io (workflow "Deploy site").
Check the result in the repository's **Actions** tab. This file is not published on the site.

## Articles

Add a BibTeX entry to `_bibliography/papers.bib`. The publications page and the home page are generated from it.

Optional fields add buttons and extras:

- `arxiv = {2402.00946}` and `hal = {hal-04031976}`: arXiv / HAL buttons
- `pdf = {https://...}` or `pdf = {paper.pdf}` (file in `assets/pdf/`): PDF button
- `code`, `slides`, `poster`, `video`, `website`, `html`: more buttons (full URLs)
- `abstract = {...}`: an "Abs" button that unfolds the abstract (write math in Unicode, e.g. χ_Ω, ∂Ω)
- `bibtex_show = {true}`: a "Bib" button with the entry
- `selected = {true}`: also list it under "selected publications" on the home page
- `preview = {image.png}` (file in `assets/img/publication_preview/`): thumbnail
- `abbr = {M2AN}`: venue badge; give it a link in `_data/venues.yml`

Co-author names become links when they are listed in `_data/coauthors.yml`.
Also add the paper to the `Publications` section of `_data/cv.yml` so it appears in the PDF CV.

## Talks

Create `_talks/YYYY-MM-DD-short-name.md`:

```
---
title: "Natural gradient descent with momentum"
date: 2026-05-20
date_precision: day # day, month or year: how much of the date the talks page shows
type: "Invited talk"
event: "Some Conference 2026"
event_url: "https://conference.example.org"
location: "City, Country"
slides: "https://github.com/agussomacal/presentations/blob/main/2026%20-%2005%20-%20Some%20Conference/slides.pdf"
video: "https://www.youtube.com/watch?v=..." # optional
description: "Some Conference 2026 · City, Country · 20 May 2026"
---

Joint work with Anthony Nouy.

**Abstract.** The abstract goes here (Markdown and $\LaTeX$ math are fine).
```

The talk appears on `/talks/` grouped by year. If the file has a body (text below the `---`), the title links to its own page,
which shows the `description` line under the title and the body below it.
Upcoming talks can be added in advance: `future: true` in `_config.yml` publishes items dated in the future.
Add the talk to the `Talks` section of `_data/cv.yml` too, if it should be in the PDF CV.

## HTML presentations

`slides:` can point to any URL, so an HTML deck only needs to be online somewhere. Two options:

1. **From the `presentations` repository (recommended).** Turn on GitHub Pages for that repository
   (Settings → Pages → deploy from a branch or with a GitHub Action). Everything it publishes is then served at
   `https://agussomacal.github.io/presentations/...`. For a Slidev deck, build it with the matching base path:

   ```bash
   npx slidev build slides.md --base /presentations/2026-cjc/ --out dist/2026-cjc
   ```

   and publish the `dist/` folder. For manim-slides, `manim-slides convert <Scenes> index.html` produces an `index.html`
   plus a folder of videos; publish both together.

2. **Inside this site.** Put the built deck in `assets/slides/<name>/` (with its `index.html` and all its files) and push.
   It is served unchanged at `https://agussomacal.github.io/assets/slides/<name>/`; set `slides: "/assets/slides/<name>/"`.
   For Slidev use `--base /assets/slides/<name>/`. Keep heavy videos out of this repository if possible.

To embed a deck in a talk's page, add this to the talk's body:

```
<iframe src="https://agussomacal.github.io/presentations/2026-cjc/" width="100%" height="500" style="border: 0" allowfullscreen></iframe>
```

## Projects

Create `_projects/N_name.md` (`N` only orders the files):

```
---
layout: page
title: Project title
description: One sentence shown on the card.
img: assets/img/some-picture.png # optional card image
importance: 2 # order within its category
category: research # research or software (see display_categories in _pages/projects.md)
github: https://github.com/agussomacal/repo # optional
related_publications: true # lists the papers cited below with {% cite key %}
---

Free Markdown text, figures, links. Cite papers from papers.bib with {% cite cohenHighOrderRecovery2025 %}.
```

To make a card link straight to an external page instead of a project page, add `redirect: https://...`.

## Teaching

Create `_teachings/YYYY-course-name.md` with `layout: course`, `title`, `description`, `year`, `term`, `location`
and optionally `instructor` and a `schedule` list. See the existing files for examples.

## News

Create `_news/YYYY-MM-DD-name.md`. Short items are shown inline on the home page:

```
---
layout: post
date: 2026-05-20
inline: true
related_posts: false
---

Our paper _Title_ was accepted in Journal. [arXiv](https://arxiv.org/abs/...)
```

## Blog posts

Create `_posts/YYYY-MM-DD-title.md` with `layout: post`, `title`, `date` and `description` in the front matter.
The blog is hidden from the menu while there are no posts: when you publish the first one, set `nav: true` in
`_pages/blog.md` and `latest_posts: enabled: true` in `_pages/about.md`.

## CV

Edit `_data/cv.yml`. It feeds both the `/cv/` page and the PDF: the "Render a CV" workflow regenerates
`assets/rendercv/rendercv_output/Agustin_Somacal_CV.pdf` on every push that changes it, and the site redeploys afterwards.
To preview the PDF locally: `pip install "rendercv[full]"` then `rendercv render _data/cv.yml --settings assets/rendercv/settings.yaml`.

## Home page, photo and links

- Text and affiliation: `_pages/about.md`
- Photo: `assets/img/prof_pic.jpg`
- Icons at the bottom of the home page (email, GitHub, Scholar, ORCID, CV): `_data/socials.yml`
- Site title, description and footer: top of `_config.yml`
