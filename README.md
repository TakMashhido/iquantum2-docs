# iQuantum2 documentation

Source of the documentation site for [iQuantum2](https://github.com/Cloudslab/iQuantum), published at
**[koustavmondal.com/iquantum2-docs](https://koustavmondal.com/iquantum2-docs/)**.

The site is built with [MkDocs](https://www.mkdocs.org/) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/).
Every push to `main` builds it and deploys it to GitHub Pages (`.github/workflows/deploy.yml`).

```bash
pip install -r requirements.txt
mkdocs serve          # live preview on http://127.0.0.1:8089
mkdocs build --strict # static site in ./site
```

| Folder | Contents |
|---|---|
| `docs/getting-started/` | installation, quick start, example catalogue |
| `docs/concepts/` | architecture, the shared clock, networks, communication, security, error correction, twins |
| `docs/guide/` | step-by-step guides, including iQuantum2 Studio with numbered screenshots |
| `docs/research/` | validation and comparison with the state of the art |
| `docs/assets/` | diagrams, figures and screenshots |

<sub>© 2026 Koustav Kumar Mondal · <a href="mailto:contact@koustavmondal.com">contact@koustavmondal.com</a></sub>
