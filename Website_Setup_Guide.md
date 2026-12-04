# Academic Website: Setup, Publishing and Maintenance

**Site:** https://jlaraya1.github.io/
**Repository:** `jlaraya1/jlaraya1.github.io` (public)
**Date:** 4 December 2026

## 1. Overview

A HugoBlox "Academic CV" template containing demo content was turned into a personal academic website and published with GitHub Pages.

| Component | Choice |
| :--- | :--- |
| Site generator | Hugo (extended) 0.162.0 with HugoBlox |
| Hosting | GitHub Pages |
| Deployment | GitHub Actions, on every push to `main` |
| Design | Blue, turquoise and white, with light and dark modes |
| Content source | LaTeX CV (commented-out items excluded) |

## 2. Changes to the template

**Design**
- `data/themes/turquoise.yaml`: colour theme
- `assets/css/custom.css`: menu accent line, section bands, title underlines, photo ring, card effects
- `config/_default/params.yaml`: theme selection, site name and description

**Build fix**
- The template failed to build locally with `assignment to entry in nil map`.
- It was fixed by an override in `layouts/_partials/functions/build_links.html`.
- If HugoBlox is upgraded, check whether this override is still needed.

**Content**
- Demo blog, courses, slides, talks, projects, publications and photo were removed.
- Pages created or rewritten: Bio, Publications, Talks, Experience, Projects, Training.
- The downloadable CV was replaced.

## 3. Publishing procedure

### 3.1 Install and log in (Ubuntu)

The GitHub CLI (`gh`) must be installed.

```bash
sudo apt update
sudo apt install git
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
gh auth login --hostname github.com --git-protocol ssh --web
gh auth status
```

On the first SSH connection, compare the host fingerprint with GitHub's published fingerprints before accepting it.

### 3.2 Name the repository

A site at `https://<username>.github.io/` needs a repository named `<username>.github.io`. The existing repository was renamed:

```bash
gh repo rename jlaraya1.github.io --repo jlaraya1/jlaraya.github.io
```

### 3.3 Clone and back up

```bash
cd ~/Downloads
gh repo clone jlaraya1/jlaraya1.github.io site-update
git -C site-update push origin HEAD:refs/heads/backup-before-redesign
```

### 3.4 Copy in the new site

**Warning:** `rsync --delete` removes anything in the destination that is not in the source. This was a one-time replacement. Do not rerun it with the old zip, as that would undo later edits.

```bash
rm -rf /tmp/newsite
unzip -q ~/Downloads/jlaraya.github.io-cv.zip -d /tmp/newsite
ls /tmp/newsite/jlaraya.github.io-main      # confirm before continuing
rsync -a --delete --exclude='.git' /tmp/newsite/jlaraya.github.io-main/ ~/Downloads/site-update/
```

### 3.5 Review, commit and push

```bash
cd ~/Downloads/site-update
git add -A
git status          # check every deletion
git commit -m "Turquoise redesign and CV content"
git push
```

### 3.6 Enable GitHub Pages

1. Go to **Settings → Pages → Build and deployment**.
2. Set **Source** to **GitHub Actions** (not "Deploy from a branch").
3. Run the workflow if needed:

```bash
gh workflow run deploy.yml
gh run watch
```

## 4. Problems encountered

| Symptom | Resolution |
| :--- | :--- |
| `You are not logged into any GitHub hosts` | Run `gh auth login` again and finish the browser step |
| Terminal shows `>` and waits | An incomplete command; press Ctrl+C |
| GPU warnings in the terminal | Unrelated to the commands; a new terminal was used |
| `unable to find git executable in PATH` | `sudo apt install git` |
| Pages set to build from the `main` branch | Change **Source** to **GitHub Actions** |

## 5. Maintenance

### Edit and publish

```bash
cd ~/Downloads/site-update
git pull
# edit files
git add <files>
git commit -m "Describe the change"
git push
```

Files can also be edited directly on GitHub.

### Where things live

| To change | File |
| :--- | :--- |
| Summary, role, education, jobs, links | `data/authors/me.yaml` |
| Home page | `content/_index.md` |
| Publications and patent | `content/publications/_index.md` |
| Talks | `content/talks/_index.md` |
| Skills and languages | `content/experience.md` |
| Projects | `content/projects/_index.md` |
| Training | `content/training/_index.md` |
| Menu | `config/_default/menus.yaml` |
| Downloadable CV | `static/uploads/resume.pdf` |
| Colours and styling | `data/themes/turquoise.yaml`, `assets/css/custom.css` |

Replacing the CV PDF does not update the web pages. Edit both.

### Undo the redesign

This returns the site's files to their state before the redesign, including the demo content. It may report conflicts if the same files were edited later.

```bash
cd ~/Downloads/site-update
git pull
git revert a59e074
git push
```

## 6. Open items

- [ ] Add a profile photo (`assets/media/authors/me.png`)
- [ ] Add Google Scholar and ResearchGate links to the site, and correct them in the CV
- [ ] Test the ORCID, DOI and Download CV links
- [ ] Decide whether the public CV should show phone number and nationality (earlier versions stay in Git history)
- [ ] Add the street address line to the local `.tex` file if still missing
- [ ] Review the footer licence (CC BY-NC-ND, inherited from the template)
- [ ] Set `baseURL` in `config/_default/hugo.yaml` to `https://jlaraya1.github.io/` (the deployment already overrides it)
- [ ] Check the scheduled "Upgrade HugoBlox" workflow's proposals carefully before accepting them
