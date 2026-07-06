# Yashdeep Srivastava — Academic Profile

A single-page academic website built from the CV, with a light/dark theme toggle, a research-pathway diagram, tabbed publications, and full sections for education, teaching experience, skills, awards, and contact details.

## Contents

```
.
├── index.html        # the whole site (HTML + CSS + JS in one file)
├── assets/
│   └── profile.jpg   # profile photo
└── README.md
```

## View it locally

Just open `index.html` in any browser — no build step, no dependencies (only Google Fonts loads over the network).

## Publish free on GitHub Pages

1. Create a new GitHub repository (e.g. `yashdeep-academic-profile`).
2. Upload `index.html`, the `assets/` folder, and this `README.md` to the repo (drag-and-drop on github.com works, or use git):
   ```bash
   git init
   git add .
   git commit -m "Add academic profile site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to "Deploy from a branch," pick the `main` branch and `/ (root)` folder, then **Save**.
5. After a minute, the site will be live at:
   `https://<your-username>.github.io/<repo-name>/`

## Customizing

- **Theme colors** — edit the `:root` and `html.dark` CSS variables near the top of `index.html`.
- **Content** — every section is plain HTML further down the same file; edit text directly.
- **Photo** — replace `assets/profile.jpg` with a new image of the same filename, or update the `src` in the `<img>` tag under the hero section.
