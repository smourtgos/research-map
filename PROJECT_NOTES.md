# Project notes: Research Agenda Mapped

Read this at the start of every session in this folder. Last updated 2026-12-18 (project closed
out for now; everything below is current).

## Status at a glance

- **Live and done.** The map is published at <https://smourtgos.github.io/research-map/> and shown
  at the top of <https://smourtgos.netlify.app/publications/>.
- **Contents:** 51 entries in 7 themes, with 82 links (36 across themes). Of the entries, 38 are
  journal articles, 4 book chapters, 1 the dissertation, 7 working papers and 1 OSF
  pre-registration. Years run 2018–2026.
- **Repos:** this folder is the git repo `smourtgos/research-map` (public). It is clean and in sync
  with GitHub. The website is the separate repo `smourtgos/academic-website`.
- **Nothing is half-finished.** The open items below are optional improvements.

## Open items (pick up here)

1. **Dissertation abstract (the one real gap).** `mourtgos2024dissertation` in `papers.yaml`
   currently quotes the "Decoding the Narrative" blog post as a stand-in. Paste in the real
   abstract from ProQuest 3119868274 (<https://www.proquest.com/docview/3119868274>).
2. **Review the themes.** The seven names and assignments are Claude's first draft (Scott added
   the technology theme). Rename themes or move papers in `themes.yaml` as you see fit.
3. **When a working paper is published:** in `papers.yaml`, delete `status: working`, set `venue`,
   `year` and `url` (DOI) to the journal version, set `posted:` to the working-paper year, and swap
   in the journal abstract if it changed. There are 7 working papers: signal detection, drones
   RCTs, ALPR, criminogenic entropy, drug decriminalization, Indecent Exposure, and BWC
   investigations.
4. **Drones pre-registration** (`mourtgos2025dronesprereg`): this is its own dot at Scott's
   request. If you'd rather show one dot per study, remove it and set `posted: 2025` on
   `mourtgos2026drones` once that paper is published.
5. **Forthcoming Waveland chapters** (Critical Issues in Policing, 9th ed.): "Police vehicle
   pursuits: Risk, discretion, and proportionality" and "Drones as first responders: Taking stock
   and looking ahead". Add them once they're out and have an abstract or summary.
6. **Google Scholar profile cleanup (Scott's call):**
   - Two entries that aren't his: "AND JOURNAL OF … Mineralogical Magazine (1961)" and
     "RESEARCH SYMPOSIUM ON PUBLIC SECTOR BRANDING AND MARKETING".
   - Duplicates and stubs: a stray "Assessing" entry (a broken SSRN copy of the Barnes v. Felix
     paper), an undated "Policing: An International Journal" stub, and "Citizen attitudes
     towards … AI in policing" with no venue.
7. **Website `node_modules` on this Mac (s.mourtgos).** iCloud has offloaded most of
   `academic-website/node_modules` and some old git pack files to the cloud, so `npm run dev`
   hangs with no output. Run `npm ci` in the website folder before working on the site here.
   This doesn't affect the live site.

## How it works

```
papers.yaml + themes.yaml   (edit here, then git push)
        │
        ▼
GitHub Actions on smourtgos/research-map runs build.py
        │
        ▼
GitHub Pages: smourtgos.github.io/research-map/research-map.js   (the whole map in one file)
        │
        ▼
smourtgos.netlify.app/publications/ loads that file with one <script> tag
```

- The website never needs to change when the map changes. The Publications page always loads
  the latest `research-map.js` from GitHub Pages.
- `build.py` computes the layout once at build time, so every visitor sees the same picture. The
  local build and the GitHub build give byte-identical output (checked 2026-12-18).

## Files in this folder

| File | What it is |
|---|---|
| `papers.yaml` | All 51 entries: key, title, optional `handle` (short hover label), authors, year, `status`, `posted`, venue, url, abstract. Comments at the top explain every field. |
| `themes.yaml` | Theme names, colors and paper keys, in ring order; `cut:` and `add:` link fixes; `ignore_words:`. |
| `build.py`, `src/` | The template's code (research-map v1.0.0), unchanged. `src/map.css` holds the map's colors and fonts. `src/page.html` is the standalone page. |
| `.github/workflows/pages.yml` | The upstream workflow: on each push to `main`, build and deploy to Pages. |
| `requirements.txt` | `pyyaml==6.0.5`, the only dependency. |
| `.claude/launch.json` | Local preview of `site/` on port 8765, using relative paths. |
| `README.md` | Short public README for the GitHub repo. |
| `LICENSE`, `CHANGELOG.md` | From the template (MIT, credit to Yiqing Xu). Keep them. |
| `site/`, `.venv/` | Machine-local build output and Python environment. Gitignored; never sync or commit. |

`papers.yaml` was generated once, on 2026-12-18, by a throwaway script that wasn't kept. From now
on the two YAML files are the source of truth: edit them by hand.

## Everyday tasks

**Build and preview locally** (from this folder):
```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt   # once per machine
.venv/bin/python build.py                                            # writes site/
```
Then open `site/index.html`, or ask Claude to start the `research-map` preview. The build prints
`N papers, N themes, N links`. If something is wrong it stops and says what, for example "these
papers have no theme yet: …".

**Publish:** `git pull`, edit, rebuild locally to check, then `git commit` and `git push`. The
Actions run takes about 1 minute; check it with `gh run list -R smourtgos/research-map`. The
website picks up the change by itself.

**Add a paper:**
1. Add an entry to `papers.yaml`. Keys follow `firstauthorYEARword`, e.g. `mourtgos2022turnover`.
   Put a title in quotes if it contains a colon. Add a `handle:` if the title is long.
2. Add its key to exactly one theme in `themes.yaml`.
3. Rebuild, point at the new dot, and check its links. If a link is only shared method words,
   add a `cut:`. If two papers belong together but share few words, add an `add:`.
4. To fetch a title, year and abstract by DOI, using only the standard library:
   ```bash
   python3 -c "import json,urllib.request,sys; w=json.load(urllib.request.urlopen('https://api.openalex.org/works/doi:'+sys.argv[1])); inv=w.get('abstract_inverted_index') or {}; pos={i:t for t,ix in inv.items() for i in ix}; print(w['title'], w['publication_year']); print(' '.join(pos[i] for i in sorted(pos)))" 10.1111/1745-9133.12556
   ```
   OpenAlex's reconstructed abstracts can lose special characters (it turned I² into "I 2"), and
   structured abstracts keep labels such as "Research summary". Clean those up by hand.

**Update the template:** copy a newer `build.py` and `src/` from
<https://github.com/xuyiqing/research-map>, keep the two YAML files, rebuild, and check.

## Contents and decisions

**Themes, in ring order** (related themes sit next to each other):

| Theme | Color | Papers | What's in it |
|---|---|---|---|
| False confessions and interrogation | `#a8003b` | 5 | FCWC risk, lab paradigm meta-analysis, deceptive interrogation bans, reply to Smith, signal detection |
| Victims and investigations | `#7b5e8f` | 5 | SAK testing, rape-investigation training (article and chapter), DV calls during COVID, forensic interviewers' emotional labor |
| Crime policy and evaluation | `#5f8a3a` | 6 | Columbia MAC, criminogenic entropy, p-values decision framework, drug decriminalization, hot spots, prosecutorial deterrence |
| Police workforce and de-policing | `#b07d1a` | 13 | turnover (×2), staffing and response times, staffing shortages and public opinion, proactivity, de-policing (Criminology, LAPD), "war on cops", rhetoric of de-policing, arrest restrictions, COVID vaccine, face fits, qualitative coding vs NLP |
| Policing technology | `#2f7f7a` | 6 | drones RCTs and pre-registration, ALPR, BWC activations, BWC investigations, AI perceptions |
| Oversight, trust and accountability | `#5a5ea8` | 7 | civilian oversight (PNAS Nexus, CPP, JPAM), conduct unbecoming, police-public trust (BSP, chapter, CJPR) |
| Use of force and public judgment | `#0b4f6c` | 9 | pursuits, Barnes v. Felix, avertogenic deaths, news headlines, dissertation, handbook chapter, ordinality, De-fanged, public perceptions |

The colors are the template's own palette.

- **Policing technology** (added at Scott's request) holds only papers whose subject is a
  technology. Papers that use ML or NLP only as a research method stayed in their topic themes:
  Rhetoric of De-Policing, Speaking of Reform, News Headline Themes, the dissertation, and
  Through Thick and Thin. Through Thick and Thin is the one to move if the theme becomes
  "technology and data science".
- **Hand link fixes in `themes.yaml`:** 12 `cut:` entries remove links that shared only method or
  generic words (e.g. Bayesian time series, "risk", "public opinion"); each has a comment saying
  why. 4 `add:` entries:
  - dissertation ↔ news headlines
  - rhetoric of de-policing ↔ police trust in the public
  - emotional labor ↔ rape-investigation training
  - ALPR ↔ drones
- **`ignore_words:`** police, officers, law enforcement and similar words, which appear in nearly
  every abstract and say nothing about topic.

## Where the paper data came from (Dec. 2026)

- **Which works to include:** the Google Scholar profile (user `ypvpo1gAAAAJ`, 70 entries), checked
  against ORCID 0000-0002-7486-9150, OpenAlex author A5016445459 and the CV on
  smourtgos.netlify.app. Scholar blocks automated access with a CAPTCHA; Scott solved it in the
  browser pane. OpenAlex, ORCID and Crossref need no login.
- **Titles, journals, authors:** Crossref, by DOI. Author names are standardized to one spelling
  per person (e.g. "Ian T. Adams"). Scott's name must stay exactly `Scott M. Mourtgos` to be
  bolded on the cards.
- **Years:** as Google Scholar shows them, i.e. the journal issue year, so the online-first year
  can be a year earlier.
- **Abstracts:** OpenAlex, except for these:
  - Rhetoric of de-policing (2019): from the publications page of Scott's homepage.
  - Rape-investigation training (JCJ 2021): from Semantic Scholar.
  - Use-of-force handbook chapter (2025): from the Edward Elgar page.
  - Through Thick and Thin (JQ 2026): the Applied Police Briefings summary of the same study.
  - Drones pre-registration: from OpenAlex/OSF.
  - **Dissertation:** a placeholder (open item 1).
- **Merged:** a preprint that later appeared in a journal is listed once, under the journal, with
  `posted:` set to the preprint's year (10 papers have this). Examples:
  - Public Pressure or Peer Influence → Police Reform from the Top Down
  - Between the Lines → News Headline Themes
  - Reasonable Doubt → Recalibrating
  - Measuring Compliance → What Do Laboratory Paradigms Measure
- **Drones pre-registration** (`mourtgos2025dronesprereg`, doi 10.17605/osf.io/dba3e): added at
  Scott's request even though it isn't on Scholar. It was registered 2025-10-02 and made public
  2026-06-01, so the map dates it 2025 although OpenAlex says 2026. It's a hollow dot with venue
  "Pre-registration (OSF)".
- **Left out on purpose:**
  - Not research articles: the guest editorial, the corrigendum, the Police Chief magazine
    piece, the LSE/USApp blog post and The Conversation piece.
  - The Applied Police Briefings version of the 2022 turnover paper, which duplicates it.
  - The two forthcoming Waveland chapters (open item 5).
  - The misattributed Scholar entries (open item 6).

## Website integration

- **File:** `academic-website/src/pages/publications/index.astro`, right under the
  "Publications" heading (commit 9d8353e, 2026-12-18). It's a "Research map" heading, one line of
  instructions, and a white rounded panel holding:
  ```html
  <div data-research-map></div>
  <script is:inline src="https://smourtgos.github.io/research-map/research-map.js"></script>
  ```
- `is:inline` stops Astro from bundling or rewriting the script tag.
- The white panel is there because the map has light colors only. It stays white when the site
  is in dark mode, so labels stay readable.
- The website repo also gets automatic "Drone tracker update" commits, so always `git pull`
  before pushing website changes.

## Machine portability (both Macs: s.mourtgos and mourtgosstudio)

- No absolute `/Users/...` paths anywhere in synced files. Check before ending a session:
  `grep -rIn "/Users/" . --exclude-dir=.venv --exclude-dir=node_modules --exclude-dir=__pycache__ --exclude-dir=.git`
  (The only hits should be these two lines of the notes.)
- `.venv/` and `site/` are machine-local: never sync, commit or repair them. Rebuild with the
  commands under "Build and preview locally".
- **Publishing:** the only publish path is a push to GitHub, where the Action rebuilds `site/` from
  the committed YAML. Never hand-copy a local `site/` folder onto a website, because it can be out
  of date on either machine.
- **Git and cloud sync:** this folder syncs by cloud and is also a git repo. GitHub is the source
  of truth, so run `git pull` before editing on either Mac.
- `gh` is logged in as `smourtgos` on the s.mourtgos Mac. The other Mac needs `gh auth login` (or
  plain git credentials) before it can push. No other secrets are needed.

## Troubleshooting

- **The build stops with a message:** it names the problem, e.g. a paper with no theme, a key in
  two themes, or a colon in an unquoted title.
- **The Action failed:** run `gh run list -R smourtgos/research-map`, then
  `gh run view <id> -R smourtgos/research-map --log-failed`, or see the repo's Actions tab.
- **The map is missing on the website:** check that
  <https://smourtgos.github.io/research-map/research-map.js> loads. If it does, the problem is on
  the website side.
- **Google Scholar shows a CAPTCHA:** solve it yourself in the browser pane; Claude can't. Or work
  from OpenAlex, ORCID and Crossref.
- **`npm run dev` hangs with no output on the website:** iCloud has offloaded `node_modules`. Run
  `npm ci` in the website folder (open item 7).

## History

- 2026-12-18:
  - **Built:** studied xuyiqing/research-map and collected the works from Scholar, ORCID,
    OpenAlex, Crossref and the CV. First build: 50 papers, 6 themes, 78 links. Checked in the
    browser (map, cards, timeline, phone).
  - **Drones pre-registration:** added at Scott's request, giving 51 entries and 81 links.
  - **Policing technology theme:** added (7 themes, 82 links, 36 across themes). Hand link ALPR ↔
    drones.
  - **Published:** created the public repo `smourtgos/research-map`, set the Pages source to
    GitHub Actions, and pushed. The Actions run passed, and its `research-map.js` was
    byte-identical to the local build.
  - **On the website:** added the map to the Publications page, previewed it locally (light, dark,
    cards, phone), and pushed at Scott's request (commit 9d8353e). Live on Netlify about 30 s
    later; checked in the browser.
  - **Notes:** rewrote these notes as a full hand-off. Corrected the earlier count of entry types
    (it had said 40 published and 10 working papers).
