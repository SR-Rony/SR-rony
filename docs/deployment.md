# Deployment Guide

Deploy your GitHub profile README to appear on your public GitHub profile page.

## Step 1 — Create the Profile Repository

1. Go to [github.com/new](https://github.com/new).
2. Set the repository name to **`SR-Rony`** (must match your username exactly).
3. Set visibility to **Public**.
4. Initialize with a README (optional — you can push your local copy instead).

## Step 2 — Push Your Files

From your local project directory:

```bash
git remote add origin https://github.com/SR-Rony/SR-Rony.git
git branch -M main
git add README.md assets/ .github/ docs/
git commit -m "feat: add GitHub profile README"
git push -u origin main
```

## Step 3 — Confirm Profile Display

GitHub automatically renders `README.md` from the `SR-Rony/SR-Rony` repository on your profile page.

Visit: [https://github.com/SR-Rony](https://github.com/SR-Rony)

## Step 4 — Enable Workflows

1. Open **Actions** tab in the repository.
2. Enable workflows if prompted.
3. Run `Generate Snake` manually once to create the first snake animation.
4. Optionally add `WAKATIME_API_KEY` secret for coding stats.

## Asset Requirements

| File | Purpose |
|:-----|:--------|
| `assets/profile.png` | Circular profile photo |
| `assets/banner.png` | Hero banner image |
| `assets/banner.svg` | SVG header fallback |
| `assets/wave.svg` | Section divider |
| `assets/footer.svg` | Footer graphic |
| `assets/animations/` | Auto-generated snake GIF/SVG |

## Troubleshooting

**Images not loading**
- Ensure `assets/` is committed and pushed.
- Use relative paths: `./assets/profile.png`.

**Stats cards empty**
- Confirm username is `SR-Rony` in all stat URLs.
- Public activity is required for some widgets.

**Snake animation missing**
- Run the snake workflow manually from the Actions tab.
- Wait for the commit it creates, then refresh README.

## Live Links

- Portfolio: [sr-portfolio-lac.vercel.app](https://sr-portfolio-lac.vercel.app/)
- Email: srronydeveloper@gmail.com
- LinkedIn: [linkedin.com/in/sr-rony-100520418](https://www.linkedin.com/in/sr-rony-100520418/)
