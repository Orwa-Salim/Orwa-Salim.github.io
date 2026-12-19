# Orwa Bafaqeer · Personal profile site

Personal business profile of **Orwa Bafaqeer**, Senior DevOps / DevSecOps / Platform & SRE Engineer based in Riyadh, Saudi Arabia.

Live at **https://orwa-salim.github.io** (GitHub Pages, served from the `main` branch root).

## What's on the page

| Section | Content |
|---|---|
| Hero | Photo inside an animated orbit of social accounts, typed job titles, key numbers |
| About | Short summary and "What I can help with" |
| Impact | Eight focus areas: AI for operations, Security (DevSecOps), Disaster recovery, Incident response, GitOps & platform, Automation & self-service, Cost optimization, SRE & reliability |
| Experience | Timeline of roles at Jisr, 2021 to present |
| Skills | Grouped tools and technologies |
| Writing & speaking | Articles, case studies and the DevOps workshop |
| Certifications | Licences and certificates |
| Contact | Location, email, LinkedIn, GitHub, Medium, WhatsApp |

## Files

| File | What |
|---|---|
| `index.html` | The whole site: HTML, CSS and JavaScript in one file |
| `photo.jpg` | Profile photo (440 x 440) |
| `Orwa-Bafaqeer-CV.pdf` | One-page CV (ATS-friendly), linked from the Download CV buttons |
| `favicon.png`, `apple-touch-icon.png` | Browser tab and home-screen icons, made from the photo |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without Jekyll |
| `README.md` | This file |

No build step and no dependencies to install. Fonts (Space Grotesk, Inter) come from Google Fonts and icons from Font Awesome 6.5.1 on cdnjs.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly also works.

## Editing

All content lives in `index.html`:

- **Hero text, About, numbers**: plain HTML near the top of `<body>`. The numbers count up from `data-n` (value), `data-p` (prefix) and `data-s` (suffix).
- **Lists**: JavaScript arrays at the start of the `<script>` block:
  - `S`: social accounts (orbit and contact cards)
  - `HL`: the eight Impact cards
  - `J`: experience timeline
  - `K`: skill groups
  - `P`: writing and speaking
  - `C`: certifications
  - `R`: the job titles typed in the hero
- **Colours**: CSS variables in `:root` (`--navy`, `--blue`, `--cyan`, `--acc`). Light and dark themes follow the visitor's system setting.

## Animations

Drifting network mesh behind the hero, typed job titles, the social-account orbit (pauses on hover), count-up numbers, scroll reveals, a timeline that fills as you scroll, and a scroll progress bar. All motion turns off for visitors who set "reduce motion" in their system.

## Deploy

Commit and push to `main`; GitHub Pages publishes it within a minute or two.
