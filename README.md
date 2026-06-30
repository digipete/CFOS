# CustomerFirst OS

CustomerFirst OS is a living operating system for how we think, decide, deliver and learn.

## Run locally

```bash
pip install -r requirements.txt
mkdocs serve
```

Then open `http://127.0.0.1:8000`.

## Deploy

Push to `main`. GitHub Actions will build the MkDocs site and deploy it to GitHub Pages.

## Important

In `mkdocs.yml`, navigation paths must be relative to the `docs/` folder:

```yaml
nav:
  - Home: index.md
  - Philosophy:
      - Why: philosophy/why.md
```

Do **not** use `docs/philosophy/why.md`.
