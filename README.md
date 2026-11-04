# RunSummarizer landing page

Static site for RunSummarizer: the landing page (`/`) and the privacy policy (`/privacy/`).
Plain HTML and CSS, no build step.

## Deploy (Cloudflare Pages)

- Framework preset: None
- Build command: (empty)
- Build output directory: `/`

## Local preview

```bash
python -m http.server 8788
```

`logo-512.png` is the square logo for app directory listings (e.g. intervals.icu OAuth registration); `logo-128.png` and `logo-180.png` are the favicon and touch icon. All three are made from `frontend/public/logo.jpg` in the RunSummarizer repo, padded to a square.
