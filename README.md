# Vasanthakumar S | Cloud Engineer Portfolio

Personal portfolio site for an AWS Certified Solutions Architect with 5+ years of cloud experience.

**Live site:** `https://<your-github-username>.github.io/<repo-name>/`

## Stack
Static HTML, CSS and a tiny bit of JavaScript. No build step, no dependencies.

## Structure
```
index.html        # all content
style.css         # styling
script.js         # footer year
assets/           # resume PDF
.github/workflows/pages.yml   # auto-deploy to GitHub Pages
```

## Run locally
```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy (GitHub Pages)
1. Create a repo, e.g. `portfolio` (or `<username>.github.io` for a root URL).
2. Push this folder to the `main` branch.
3. In the repo: **Settings → Pages → Source: GitHub Actions**.
4. The included workflow publishes the site on every push.

## Contact
vasanthakumar1280@gmail.com · [LinkedIn](https://linkedin.com/in/vasantha-k-262417307)
