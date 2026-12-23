# Generative Cinematographer

Academic project page for **Generative Cinematographer: Composing Camera and Object Motion in 3D**.

**Website:** https://generative-cinematographer.github.io/

The page explains the method and includes interactive illustrations, authored 3D motion, generated results, and side-by-side video comparisons. All website assets are committed here and served directly by GitHub Pages. No S3 bucket, tunnel, login, external font service, or third-party video player is needed.

## Contents

- `site/`: deployable HTML, figures, PDFs, images, and MP4 videos.
- `src/page.html`: page content and styles.
- `src/app.js`: interactive figures, selectors, and video playback.
- `src/gallery-data.json`: the 16 examples with relative paths to the packaged media.
- `scripts/build.py`: dependency-free, deterministic HTML build and asset checks.
- `scripts/serve.mjs`: local preview server with MP4 byte-range support.
- `.github/workflows/pages.yml`: validates and deploys only `site/` on pushes to `main`.
- `src/paper.json`: paper facts (from arXiv and this page) behind the search, citation and agent metadata.
- `src/meta-head.html`: the `<head>` metadata block that `build.py` inserts at `__META__`: `index, follow`, description, canonical, Google Scholar `citation_*` tags, Open Graph / X card tags and a schema.org `ScholarlyArticle` JSON-LD record.
- `site/llms.txt`, `site/citation.bib`, `site/robots.txt`, `site/sitemap.xml`, `CITATION.cff`: plain-text summary for language-model agents, BibTeX, crawler files and GitHub's "Cite this repository" file.

## Search and agent metadata

The metadata is generated from `src/paper.json`. When the paper facts change (title, authors, venue, abstract, links), update `src/paper.json` and regenerate `src/meta-head.html` and the root files together, then rebuild. `build.py --check` fails if the metadata block is missing, the page is `noindex`, the JSON-LD does not parse, a metadata URL points outside the allowed targets, or a root file is missing. Nothing visible on the page depends on these files.

`site/b5eb6f6ca4fb64c04c841034ef9509ea.txt` is the [IndexNow](https://www.indexnow.org/) key file: it lets the site notify Bing and other IndexNow engines when the page changes. Keep it. After a content change is deployed, submit the URL again:

```sh
curl "https://api.indexnow.org/indexnow?url=https://generative-cinematographer.github.io/&key=b5eb6f6ca4fb64c04c841034ef9509ea"
```

## Paper

**Generative Cinematographer: Composing Camera and Object Motion in 3D.** Jiahan Zhang, Chaohao Yang, Namitha Guruprasad, Vivekjyoti Banerjee, Trong-Tung Nguyen, Alan Yuille, Anand Bhattad (Johns Hopkins University). [arXiv:2610.02180](https://arxiv.org/abs/2610.02180) · [Code](https://github.com/vanillaer/GenCine)

GenCine lifts a single image into an editable 3D scene scaffold where camera paths and foreground motion are authored together with local 3D motion handles, then conditions a pretrained Wan video model on world-space correspondence maps through a lightweight guidance branch and LoRA adapters.

```bibtex
@misc{zhang2026generativecinematographer,
  title  = {Generative Cinematographer: Composing Camera and Object Motion in 3D},
  author = {Zhang, Jiahan and Yang, Chaohao and Guruprasad, Namitha and Banerjee, Vivekjyoti
            and Nguyen, Trong-Tung and Yuille, Alan and Bhattad, Anand},
  year   = {2026},
  eprint = {2610.02180},
  archivePrefix = {arXiv}
}
```

The exported media are included, so building the website does not require the research environment or access to the original rendering jobs. Media files use ordinary Git blobs, not Git LFS.

## Edit and preview

Use Python 3.9 or later to build, and Node.js 18 or later to preview:

```sh
python3 scripts/build.py
python3 scripts/build.py --check
node scripts/serve.mjs
```

Open `http://localhost:8780`. Edit the files in `src/`, rebuild, and commit the source and updated `site/index.html`. To replace an asset, update the corresponding file under `site/` and its relative path in the source if necessary.

## Publication and privacy

GitHub Actions deploys with its built-in short-lived credentials. No personal access token or repository secret is required by the workflow.

The page contains no visitor analytics, tracking pixels, cookies, local storage, telemetry, or remote embeds. Its Content Security Policy restricts assets to the same origin and blocks scripted network connections. The browser referrer policy is `no-referrer`.
