# Project notes: Research Agenda Mapped

Read this at the start of every session in this folder.

## What this is

A research map of Scott's publications, built with the template
[xuyiqing/research-map](https://github.com/xuyiqing/research-map) (v1.0.0, MIT license).
Each paper is a dot, each of seven themes is a bubble, and links come from shared words in titles
and abstracts (TF-IDF), with hand fixes in `themes.yaml`. Started 2026-12-18.

- `papers.yaml`: 51 entries (40 published works, including 4 book chapters and the dissertation,
  plus 10 working papers and 1 OSF pre-registration).
- `themes.yaml`: 7 themes (a first draft for Scott to rename or reshuffle), plus `cut:`/`add:` link
  fixes and `ignore_words:`. Ring order: interrogation, victims, crime policy, workforce,
  technology, oversight, use of force.
- **Policing technology theme** (added at Scott's request): drones RCTs and pre-registration,
  license plate readers, both body-worn camera papers, and AI in policing. Left out on purpose:
  papers that use machine learning or NLP only as a research method (Through Thick and Thin,
  Rhetoric of De-Policing, Speaking of Reform, News Headline Themes, the dissertation). Through
  Thick and Thin is the one to move if the theme is broadened to "technology and data science".
- `build.py`, `src/`: the template's code, unchanged. To update it, copy a newer `build.py` and `src/`
  from upstream and keep the two YAML files.
- `.github/workflows/pages.yml`: the upstream workflow, which builds and publishes on push to `main`.
- `.claude/launch.json`: a preview server for `site/` on port 8765 (relative paths only).

## Where the paper data came from (Dec. 2026)

- **Which works to include:** the Google Scholar profile (user `ypvpo1gAAAAJ`, 70 entries), checked
  against ORCID 0000-0002-7486-9150, OpenAlex author A5016445459 and the CV on smourtgos.netlify.app.
- **Titles, journals, authors:** Crossref, by DOI. **Years:** as Google Scholar shows them (the
  journal issue year, so the online-first year can be earlier).
- **Abstracts:** OpenAlex, except for these:
  - Rhetoric of de-policing (2019): taken from the homepage publications page.
  - Rape-investigation training (JCJ 2021): taken from Semantic Scholar.
  - Use-of-force handbook chapter (2025): taken from the Edward Elgar page.
  - Through Thick and Thin (JQ 2026): uses the Applied Police Briefings summary of the same study.
  - **Dissertation (2024):** a placeholder quoted from the "Decoding the Narrative" blog post.
    Replace it with the real abstract from ProQuest 3119868274.
- **Added at Scott's request (not on Scholar):** the OSF pre-registration "An Evaluation of Drones
  as First Responders in U.S. Policing" (key `mourtgos2025dronesprereg`, doi 10.17605/osf.io/dba3e).
  It is the pre-registration of the trials in `mourtgos2026drones`. It was registered 2025-10-02 and
  made public 2026-06-01, so the map dates it 2025 although OpenAlex says 2026. It is shown as a
  hollow dot with venue "Pre-registration (OSF)".
- **Merged:** a preprint that later appeared in a journal is listed once, under the journal, with
  `posted:` set to the preprint's year. Examples: Public Pressure or Peer Influence → Police Reform
  from the Top Down, Between the Lines → News Headline Themes, Reasonable Doubt → Recalibrating,
  and Measuring Compliance → What Do Laboratory Paradigms Measure.
- **Left out on purpose:**
  - Not research articles: the guest editorial, the corrigendum, the Police Chief magazine piece,
    the LSE/USApp blog post and The Conversation piece.
  - The Applied Police Briefings version of the 2022 turnover paper, which duplicates the paper.
  - Two forthcoming Waveland chapters, which have no abstract and are not on Scholar.
- **Google Scholar profile junk to clean up (Scott's call):** "AND JOURNAL OF … Mineralogical
  Magazine (1961)" and "RESEARCH SYMPOSIUM ON PUBLIC SECTOR BRANDING AND MARKETING" are not his.
  Also: a stray "Assessing" entry (a broken SSRN copy of the Barnes v. Felix paper) and an undated
  "Policing: An International Journal" stub.

## How to add a paper

Add an entry to `papers.yaml` (key, title, authors, year, venue, url, abstract), add its key to one
theme in `themes.yaml`, rebuild, and check its links on the map. Use `cut:` for links that share
only method words (Bayesian structural time series, survey experiment); several such cuts are
already there.

## Machine portability (both Macs: s.mourtgos and mourtgosstudio)

- No absolute `/Users/...` paths anywhere in synced files. Check before ending a session:
  `grep -rIn "/Users/" . --exclude-dir=.venv --exclude-dir=node_modules --exclude-dir=__pycache__ --exclude-dir=.git`
- `.venv/` and `site/` are machine-local: never sync, commit or repair them. Rebuild with
  `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python build.py`.
- **Publishing:** the only publish path is a push to GitHub, where the Action rebuilds `site/`
  from the committed YAML. Never hand-copy a local `site/` folder onto a website, because it can be
  out of date on either machine. Run `git pull` before editing on either Mac.
- **Where it lives:** repo https://github.com/smourtgos/research-map (public; Pages source is
  GitHub Actions); live map at https://smourtgos.github.io/research-map/. The website
  (repo `smourtgos/academic-website`, Astro on Netlify) shows it at the top of
  `src/pages/publications/index.astro` with a `<script is:inline src=".../research-map.js">` tag,
  inside a white panel because the map has no dark-mode colors.
- **Previewing the website locally:** on this Mac iCloud had offloaded most of the website's
  `node_modules` (and old git pack files), so `npm run dev` hangs there with no output. To
  preview, clone the website from GitHub into a temp folder and run `npm ci` there, or run
  `npm ci` in the website folder itself.
- No secrets are needed.

## Status

- 2026-12-18: first build of 50 papers, 6 themes and 78 links (28 across themes). Checked in the
  browser (map, cards, timeline, phone layout). Not yet in a git repository or published.
- 2026-12-18: added the drones pre-registration, giving 51 entries and 81 links (31 across themes). It links
  to the drones RCT paper and to the staffing and response-time paper.
- 2026-12-18: added the Policing technology theme, giving 51 entries, 7 themes and 82 links (36
  across themes). Added a hand link from license plate readers to drones. Checked on desktop and
  phone; the phone layout is tighter with seven themes.
- 2026-12-18: published at https://smourtgos.github.io/research-map/. The first Actions run passed,
  and its research-map.js is byte-identical to the local build. The website change (map on the
  Publications page) was previewed locally, then pushed at Scott's request (academic-website
  commit 9d8353e). Live at https://smourtgos.netlify.app/publications/ about 30 s later.
