# ShanksMakesStuff

Source for [shanksmakesstuff.com](https://www.shanksmakesstuff.com), built by GitHub Pages' native Jekyll support. There's no build step and no Actions workflow: push to `main` and GitHub builds the site.

## Where things live

| To change | Edit |
| --- | --- |
| Home page text | `index.md` |
| Project list (home and Projects page) | `_data/projects.yml` |
| Work experience timeline | `_data/experience.yml` |
| Blog posts | `_posts/YYYY-MM-DD-slug.md` |
| Other pages | `Project-Pages/`, `Tools/`, `Links/` (Markdown) |
| Navigation (the chromosome bar) | `nav` in `_config.yml` |
| Styles | `assets/css/site.css` |
| Layouts | `_layouts/`, `_includes/` |

`Tools/AllPlot.html` is a standalone page with no front matter, so Jekyll copies it as-is.

## New blog post

Create `_posts/2027-01-15-my-post.md`:

```markdown
---
title: My post
summary: One line shown on the blog index.
---

Write in Markdown here.
```

Callouts use:

```markdown
<div class="callout" markdown="1">
<p class="callout-title">Note</p>

Text in Markdown.
</div>
```

Add `warning` to the class for a pink warning callout.

## Preview locally (optional)

```sh
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
