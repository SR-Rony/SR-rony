# Setup Guide

This repository powers the GitHub profile for [SR Rony](https://github.com/SR-Rony).

## Repository Structure

```text
??? README.md
??? assets/
?   ??? banner.svg
?   ??? banner.png
?   ??? hero.svg
?   ??? wave.svg
?   ??? footer.svg
?   ??? profile.png
?   ??? icons/
?   ??? animations/
??? .github/
?   ??? workflows/
?       ??? snake.yml
?       ??? metrics.yml
?       ??? waka.yml
??? docs/
    ??? customization.md
    ??? setup.md
    ??? deployment.md
```

## Prerequisites

- A GitHub account: [@SR-Rony](https://github.com/SR-Rony)
- A public repository named exactly `SR-Rony` (same as your username)
- Git installed locally

## Local Setup

1. Clone the profile repository:

```bash
git clone https://github.com/SR-Rony/SR-Rony.git
cd SR-Rony
```

2. Replace images in `assets/` if needed:
   - `profile.png` — circular profile photo
   - `banner.png` — workspace or hero banner

3. Edit `README.md` with your latest projects, skills, and links.

4. Commit and push:

```bash
git add .
git commit -m "update profile README"
git push origin main
```

## GitHub Actions

| Workflow | Purpose | Secret Required |
|:---------|:--------|:----------------|
| `snake.yml` | Contribution snake animation | None |
| `metrics.yml` | GitHub metrics SVG | `GITHUB_TOKEN` (auto) |
| `waka.yml` | Coding time stats | `WAKATIME_API_KEY` |

### Enable WakaTime (optional)

1. Create an account at [wakatime.com](https://wakatime.com).
2. Copy your API key from account settings.
3. Add it as a repository secret: `Settings ? Secrets ? WAKATIME_API_KEY`.

## Verify

After pushing, visit [github.com/SR-Rony](https://github.com/SR-Rony) and confirm:

- README renders correctly
- Profile and banner images load
- Stats widgets display data
- GitHub Actions run without errors
