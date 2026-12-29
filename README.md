# Saeeda Saeed Salahudeen: portfolio

A one-page portfolio for GitHub Pages. Everything (text, styles, scripts and the three charts) is in `index.html`, so there is nothing to build or install.

## What is in the folder

| File | What it is |
|---|---|
| `index.html` | The whole site. |
| `cv.pdf` | The CV that the Download CV buttons serve. |
| `404.html` | The page GitHub Pages shows when someone types a wrong address. |
| `README.md` | This guide. |

Add these when you have them:

| File | What it should be |
|---|---|
| `img/photo.jpg` | A photo of you, 4:5 ratio, about 800 x 1000 px and under 200 KB. Until it exists, the hero shows your initials. |
| `img/social.png` | 1200 x 630 px. LinkedIn, WhatsApp and X show it when someone shares your link. |

## Your address: saeeda-tech.github.io

GitHub Pages serves a file called `index.html` as a site's home page, so visitors never see the word "index": the address is just `https://saeeda-tech.github.io`.

1. On GitHub, create a new public repository named exactly `saeeda-tech.github.io`.
2. Upload `index.html`, `cv.pdf`, `404.html` and `README.md` (and the `img` folder once you have a photo), then commit.
3. Open Settings > Pages. Under "Build and deployment", set Source to "Deploy from a branch", pick `main` and `/ (root)`, then save.
4. Open `https://saeeda-tech.github.io`. Changes can take up to 10 minutes to appear after each commit.

Keep the old `portfolio` repository published: several "Case study" links open its project pages at `saeeda-tech.github.io/portfolio/projects/...`.

## Editing

- All the text is in `index.html`; edit it directly.
- To change the main colour, change `--accent` (and `--gold` for the highlight) at the top of the styles.
- The experience timeline draws itself from the roles listed under it. On each `<article class="role">`, set `data-start` and `data-end` as `YYYY-MM` (or `present`), `data-kind` as `work`, `lead` or `learn`, and `data-short` as the timeline label.
- Result bars use the number in `style="--v: ..."` on each row, scaled to `--max` on the list. A row with `class="is-key"` is drawn in gold.
- The triage checker uses the robot's thresholds from the congress study (search for `gradeHR`).

## Before you share the link

1. Every link opens.
2. The LinkedIn button opens your profile.
3. The page reads well on a phone.
4. LinkedIn's Post Inspector shows the right preview image and title for your link.
