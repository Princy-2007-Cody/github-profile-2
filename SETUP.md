# GitHub Profile — 3D / Glass Theme

This is your actual **GitHub profile README** — the file that controls what people see when they visit `github.com/<your-username>`. It uses SVG graphics (not live CSS) to fake a glassmorphic/3D look, since GitHub strips real CSS effects like `backdrop-filter` from profile pages.

## Set it up

1. Create a **new repo** with the exact same name as your GitHub username (e.g. if your username is `princedev`, the repo must be named `princedev`). GitHub will detect this automatically as your special profile repo.
   - If it doesn't already exist: github.com → New repository → name = your username → check "Add a README" → Create.
2. Upload these 4 files to the root of that repo:
   - `README.md`
   - `banner.svg`
   - `card-cropsense.svg`
   - `card-triage.svg`
3. In `README.md`, replace `YOUR_USERNAME` (two places, in the stats widget URLs) with your actual GitHub username.
4. Replace the placeholder links: GitHub, LinkedIn, and email badges near the bottom.
5. Commit. Visit `github.com/<your-username>` — it's live immediately, no build step, no Pages setup needed (this is different from the portfolio site — this file directly *is* your profile).

## What's doing the "3D" work

- `banner.svg` — animated glass panels with soft drop-shadows, blurred glow orbs, and a typing-style line, all done with pure SVG (gradients + `feDropShadow` + `feGaussianBlur` filters + SMIL `<animate>` tags). This is what actually plays as "glassy" depth on a static profile page.
- `card-cropsense.svg` / `card-triage.svg` — same glass-panel technique, used as project spotlight cards.
- Skill badges and stats widgets are separate free services (shields.io and github-readme-stats) — no setup needed, they just need your username swapped in.

## Customizing further

- Colors: in each `.svg` file, edit the `stop-color` values inside the `<linearGradient>`/`<radialGradient>` tags near the top.
- Text: edit the `<text>` elements directly — name, role, project descriptions, stats.
- Cards: duplicate a card SVG file to add a third project, then add a `<td>` to the table in `README.md`.
