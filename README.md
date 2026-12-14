# Mobasher Group website

Website of the Extragalactic Astrophysics Research Group led by Bahram Mobasher
(Department of Physics & Astronomy, UC Riverside).

It is a plain static site (HTML, CSS and a little JavaScript) with **no build
step**. GitHub Pages serves the files as they are, so anyone in the group can
edit a page in the GitHub web editor and the change goes live in about a minute.

## Pages

| File | Page |
| --- | --- |
| `index.html` | Home |
| `research.html` | Research themes, figures and key papers |
| `surveys.html` | Surveys (GOODS, CANDELS, COSMOS, …) and facilities |
| `pi.html` | Bahram Mobasher: the story of his life, opportunities he created, books, embedded CV |
| `people.html` | Current members and alumni |
| `publications.html` | Searchable list of group-led papers, read from `data/publications.json` and `data/publications_extra.json` |
| `teaching.html` | Courses and educational programs |
| `outreach.html` | Public outreach (ongoing programs; talks, events & media) |
| `gallery.html` | Photos of visitors, talks, defenses and the group |
| `news.html` | All group news, read from `data/news.json` (the home page shows the newest four) |
| `404.html` | Not-found page |

Shared files: `assets/css/main.css` (all styling), `assets/js/main.js` (menu,
starfield, email buttons, figure zoom), `assets/js/news.js` (news lists),
`assets/js/publications.js` (paper list). `sitemap.xml` lists the pages for
search engines; `google37507f8cd36e5ba6.html` verifies the site in Google Search
Console, so keep it.

## Common edits

**Update Bahram's CV.** Replace `files/CV_Bahram_Mobasher.pdf` with the new
PDF (keep the file name), then in `pi.html` change the `?v=` value on the three
CV links to the first 10 characters of `sha1sum files/CV_Bahram_Mobasher.pdf`,
so browsers don't show a cached old copy. Appointments, education, honors and
committee service live only in the CV, not on the page.

**Add news.** Edit `data/news.json` only: add an entry at the top with a
`date` (`"YYYY-MM-DD"`, or `"YYYY-MM"`), a short `kind` label (`"New paper"`,
`"Congratulations"`, ...), one sentence of `text` and an optional `link`. The
home page column shows the newest four; `news.html` shows them all.

**Add a photo to the gallery.** In `gallery.html`, copy one
`<figure class="photo-card">` block, newest first. The comment in that file gives
the steps (resize to about 2000 px wide, put it in `assets/img/gallery/`).

**Add an outreach activity.** In `outreach.html`, copy one `<li>` line in
the right list (ongoing programs, or talks/events/media) and edit it; newest
first.

**Add or update a group member.** In `people.html`, copy an existing
`<article class="person">` block. The comment at the top of the file explains
the steps: add a photo to `assets/img/people/` (resize it to about 640 px; the
large originals from phones are 4–5 MB), and encode the email address with the
one-line Python command given there. Move graduates to the alumni section.

Also add the new member to the `GROUP` list at the top of
`assets/js/publications.js` (surname and first initial, plus `from`, the year
they joined). The publications page lists only papers whose first author is a
group member, written while they were here. When someone leaves, set `until`
to the year they left plus one, so papers finished in the year after they left
still count. Then change the `?v=` value on `publications.js` (see below).

**Change the menu or footer.** Edit them in `index.html` only, then run

```bash
python3 scripts/sync_layout.py
```

which copies them into every other page and highlights the current page's menu
link.

**After editing a CSS or JavaScript file**, change the `?v=` value on its
`<link>`/`<script>` tags (a find-and-replace across `*.html`) to today's date, so
browsers fetch the new version instead of a cached copy.

## Publications

The page lists papers from 2008 on (Bahram joined UCR in July 2007) whose first
author was in the group at UCR, each with a link to its free full text on arXiv.
It merges two files:

- **`data/publications.json`**: Bahram's refereed papers from NASA ADS, written by
  `scripts/update_publications.py`. Do not edit it by hand. The page picks the
  group-led ones using the `GROUP` list in `assets/js/publications.js`. The
  `ALSO` and `NOT` lists below it hold exceptions, based on whether the first
  author gives UCR as an address.
- **`data/publications_extra.json`**: edited by hand, for group papers the first
  file lacks, such as recent preprints. Every entry is shown. To add one, copy an
  entry and edit its `url`, `fulltext` (the arXiv PDF), `title`, `authors`,
  `first_author` (`"Surname, Given name"`), `pub` and `year`. An entry is hidden
  automatically once the first file has a paper with the same first-author
  surname and the same start of the title. If a preprint's title changes on
  publication, delete its entry.

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

The publication list and the news are loaded with `fetch`, so they need this
local server; opening the pages straight from disk will not show them.

## Hosting on GitHub Pages

**Settings → Pages → Build and deployment → Deploy from a branch**, branch
`main`, folder `/ (root)`. The site is at
<https://mobasher1265.github.io/mobasherlab/>. Links between pages are relative,
so the site keeps working when the repository is renamed or transferred, and with
a custom domain. The full address does appear in the `<link rel="canonical">` tag
of each page and in `sitemap.xml`; update those if the address changes.

### Transferring the repository

1. **Settings → General → Danger Zone → Transfer ownership**, enter the new
   owner's GitHub username. They must accept the transfer.
2. The new owner then adds the previous owner back under **Settings →
   Collaborators** (Write or Maintain access).
3. The new owner re-checks **Settings → Pages** and re-adds the `ADS_TOKEN`
   secret if it is missing.
4. The address changes to `https://<new-owner>.github.io/<repository>/`. GitHub
   redirects the repository's git and web URLs, but **not** the old Pages
   address, so update any links pointing to the old one, plus the canonical
   tags and `sitemap.xml`.

## Private files

`_private/` holds source material that must not be published, such as Bahram's
original CV, which includes personal phone numbers. Git ignores the folder, so it
exists only on the computer of whoever maintains the site and is never put
online. Do not copy that CV into `files/`; the version there is the public one.

## Credits

Site background: a deep field from the Vera C. Rubin Observatory
(NOIRLab/NSF/AURA), the same image used on aryana-haghjoo.github.io. Survey
and research figures are from the group's papers and the survey teams credited
on each page. This version is a redesign of the earlier group site,
[srezaeeucr/groupwebsite](https://github.com/srezaeeucr/groupwebsite).
