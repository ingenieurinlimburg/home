# Ingenieur in Limburg: landing page
 
Source of the public website of **Ingenieur in Limburg**, published at
<https://ingenieurinlimburg.github.io/home/>. It is a Hugo site on the shared
[iil-hugo-theme](https://github.com/ingenieurinlimburg/iil-hugo-theme), like the course sites. The first page
shows a card for every course; each course has one page with its metadata. The visitor chooses English or
Dutch with the language switcher in the menu.

## Adding a course

Create `content/<id>/_index.en.md` and `content/<id>/_index.nl.md` (one file per language, same folder):

```toml
+++
title = 'Chip design'            # name of the course in this language
description = 'One sentence.'    # shown on the card
weight = 40                      # order of the cards and of the menu
acronym = 'CHIP'
code = 9054                      # code in the UHasselt study guide (the ECTS sheet link is derived from it)
year = '3 ABa'
semester = 2
language = 'en'                  # language of the online course: 'en' or 'nl'
repo = 'course_chip'             # repository in the ingenieurinlimburg organisation
+++

Free text about the course.

{{< course-meta >}}
```

The online course URL is derived from `repo` (`https://ingenieurinlimburg.github.io/<repo>/`); set `site = '...'`
to override it. The card on the first page appears by itself.

## Layout

| Path | Purpose |
|---|---|
| `hugo.toml` | Site settings: languages, theme import, `[markup]`, `[outputs]` |
| `content/_index.{en,nl}.md` | The first page |
| `content/<id>/_index.{en,nl}.md` | One page per course, with the metadata in the front matter |
| `layouts/shortcodes/course-cards.html` | The grid of cards on the first page |
| `layouts/shortcodes/course-meta.html` | The metadata table and buttons on a course page |
| `i18n/{en,nl}.toml` | The texts of the two shortcodes |
| `static/css/home.css` | Styles of the cards and the metadata |

## Preview and publish

```bash
hugo mod get github.com/ingenieurinlimburg/iil-hugo-theme@v0.2.0
hugo server
```

Push to `main`; GitHub Actions builds and publishes the site. Set *Settings, Pages, Source* to **GitHub Actions**
(once). The folder `tbd/` holds the previous static page and is not part of the Hugo site.
