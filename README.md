# Scott M. Mourtgos: research map

A map of my papers. Each dot is a paper, each bubble a research area, and lines join papers on
related topics. A Timeline view lays the same papers out by year. Built with
[research-map](https://github.com/xuyiqing/research-map) by Yiqing Xu (MIT license; see `LICENSE`).

## The two files to edit

- `papers.yaml`: every paper (title, authors, year, venue, link, abstract).
- `themes.yaml`: the six research areas, which papers go in each, and hand fixes to the links.

The comments at the top of each file explain every field. Every paper must be in exactly one theme,
or the build stops and says which paper is missing.

## Build and look at it on this computer

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python build.py
```

Then open `site/index.html` in a browser. `site/` and `.venv/` are rebuilt on each machine and are
never synced or committed.

## Publish

Push this folder to a GitHub repository, then in **Settings → Pages** set **Source** to
**GitHub Actions**. Each push rebuilds the map from the YAML files and publishes it at
`https://<username>.github.io/<repository>/`. To put the map on another page, such as the
homepage, add one line where it should appear:

```html
<script src="https://<username>.github.io/<repository>/research-map.js"></script>
```

For everything else (layout options, overlapping themes, how links are computed) see the
[research-map README](https://github.com/xuyiqing/research-map#readme).
