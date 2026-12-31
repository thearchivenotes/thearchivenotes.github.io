# The Archive Notes — thearchivenotes.github.io

Static English essay site. Plain HTML + CSS, no build step, no trackers, no external fonts or scripts.
Published with GitHub Pages from the `main` branch (root).

## Layout

```
index.html                                  hub: latest essay + The Shelf links
catalog.html                                master catalog: every finished public work
posts/<slug>.html                           one essay per file
posts/_template.html                        copy this for a new essay
assets/style.css                            the whole stylesheet
favicon.svg
feed.xml                                    RSS 2.0 (add a new <item> on top)
sitemap.xml                                 add a new <url> entry
robots.txt
404.html
.nojekyll
```

## Publish the next essay (4 steps)

1. Copy `posts/_template.html` to `posts/<slug>.html` and fill in the title, `<title>`, `meta description`,
   canonical URL, `og:url`, JSON-LD, date, and body text (keep the header/footer blocks).
2. In `index.html`, move the new essay into the featured block and list the previous one under it; update the count.
3. In `feed.xml`, add a new `<item>` at the top of `<channel>`; in `sitemap.xml`, add the new `<loc>`.
4. Commit and push to `main`. GitHub Pages redeploys in about a minute.

```bash
git add -A
git commit -m "post: <slug>"
git push origin main
```

## The catalog — add a row when a new work is published

`catalog.html` is the master ledger of every finished, public work (essays, films, games, sound packs, designs).
It is plain HTML tables — no build step, no scripts, no external fonts.

When a new work goes public:

1. Add one `<tr>` to the matching category table in `catalog.html` with its number, title, type,
   status badge (`badge--live`, `badge--accepted`, `badge--review`, `badge--scheduled`, `badge--soon`),
   release date and link (or `—` when there is no public link).
2. Update that category's count in the heading and in the `Jump to` list, and the `Public works` /
   `In the works` numbers in the summary strip.
3. Update the `Last updated` date in the hero and the summary strip, plus `<lastmod>` for
   `/catalog.html` in `sitemap.xml`.
4. Public works only: never list drafts, private or unlisted uploads, rejected submissions, or
   anything with a real name, email, phone number, address or internal file path.

## Rules

- Author name is always **The Archive Notes** — never a real name, address, phone number, or email.
- No analytics, cookies, or third-party scripts.
- Every external link: `rel="noopener"` and `target="_blank"`.
