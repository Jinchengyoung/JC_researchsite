# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Academic portfolio website for **Dr. Wenhua Yang**, Assistant Professor, Department of Mechanical Engineering, Prairie View A&M University (PVAMU). Research areas: Additive Manufacturing, Data-Driven Modeling, Battery Modeling.

## Tech Stack

Plain HTML + CSS static site — no build step, no framework, no dependencies except:
- Google Fonts (Inter, Lora) loaded via CDN
- Font Awesome 6.5 icons loaded via CDN

Open `index.html` directly in any browser to preview. No server needed.

## Deploying to GitHub Pages (free hosting)

```powershell
git init
git add .
git commit -m "initial site"
gh repo create JC_researchsite --public --source=. --push
# Then in GitHub repo Settings > Pages > Deploy from branch > main / root
```

## File Structure

- `index.html` — single-page site (nav, hero, about, research, publications, awards, teaching, contact)
- `style.css` — all styles; PVAMU brand colors defined as CSS variables at the top (`--purple`, `--gold`)

## Customization Notes

- **Profile photo:** replace the `.photo-ring` placeholder in `index.html` with `<img src="photo.jpg" alt="Wenhua Yang" />`
- **Email:** currently set to `weyang@pvamu.edu` — update if different
- **Colors:** edit `--purple` and `--gold` in `:root` in `style.css`
- **Citation counts:** update manually from Google Scholar periodically
- **New publications:** add a `.pub` block in the Publications section of `index.html`

## Google Scholar

Profile: https://scholar.google.com/citations?user=KBGTdfgAAAAJ&hl=en
