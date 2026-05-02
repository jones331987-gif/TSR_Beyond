# TSR — The System Reference

A fan-built web application for the **TSR homebrew tabletop RPG system** — combining the character-building functionality of D&D Beyond and Pathbuilder, tailored specifically to TSR's rules.

---

## Features

| Page | Description |
|---|---|
| **Home** (`index.html`) | System reference overview — attributes, stats, levelling, combat rules |
| **Skills** (`compendium/skills.html`) | All 15 skills with rank unlocks and mastery perk choices |
| **Techniques** (`compendium/techniques.html`) | All physical techniques, filterable by skill and rank |
| **Spells** (`compendium/spells.html`) | All spells across 8 magic schools, filterable by school and rank |
| **Items** (`compendium/items.html`) | Weapons, armor, shields, catalysts, enchantments, alchemicals, properties glossary |
| **Boons** (`compendium/boons.html`) | All 8 starting boons with full descriptions, effects, and restrictions |
| **Builder** (`builder.html`) | 5-step character creation wizard with live calculations and GitHub save |
| **Characters** (`sheet.html`) | Character sheet viewer — load from GitHub or local file |

---

## Deployment to GitHub Pages

### 1. Create the repository

Create a **new public repository** on GitHub. You can name it anything — e.g. `tsr-site`.

### 2. Push the site files

```bash
git init
git add .
git commit -m "Initial TSR site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** → **Pages**
3. Under **Source**, select **Deploy from a branch**
4. Select **main** branch and **/ (root)** folder
5. Click **Save**

Your site will be live at:
```
https://YOUR_USERNAME.github.io/YOUR_REPO/
```

*(It may take 1–2 minutes to build for the first time.)*

---

## Character Storage Repository

Characters are saved as JSON files in a GitHub repository. This can be the **same** repo as the site, or a **separate private repo** — your choice.

### Structure

```
your-characters-repo/
└── characters/
    ├── lusina-wesson.json
    ├── katarina-valkir.json
    └── ...
```

### Creating a Personal Access Token

The builder and sheet viewer need a GitHub PAT to read and write character files.

1. Go to **GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)**
2. Click **Generate new token (classic)**
3. Give it a name (e.g. `TSR Character Manager`)
4. Set expiration as desired
5. Check the **`repo`** scope (full repository access)
6. Click **Generate token** and copy it immediately

Enter this token in the Builder (Step 5) or the Characters page. It is stored **only in your browser's localStorage** — it is never sent anywhere except directly to the GitHub API.

---

## Updating Rules Data

All game data lives in the `data/` folder as plain JSON files:

| File | Contents |
|---|---|
| `data/skills.json` | All 15 skills, ranks, passives, and mastery perks |
| `data/techniques.json` | All physical techniques by skill and rank |
| `data/spells.json` | All spells by school and rank |
| `data/items.json` | All weapons, armor, enchantments, alchemicals, and properties |
| `data/boons.json` | All 8 starting boons |

To update any rule (e.g. a technique description changes, a new item is added), edit the relevant JSON file and push the change. The site reads these files live — no rebuild required.

---

## File Structure

```
tsr-site/
├── index.html              Home / system reference
├── builder.html            Character creation wizard
├── sheet.html              Character sheet viewer
├── 404.html                GitHub Pages 404 page
├── README.md               This file
│
├── compendium/
│   ├── skills.html
│   ├── techniques.html
│   ├── spells.html
│   ├── items.html
│   └── boons.html
│
├── css/
│   └── style.css           Shared dark fantasy theme (Cinzel + Crimson Pro)
│
├── js/
│   └── (empty — all JS is inline per page)
│
└── data/
    ├── skills.json
    ├── techniques.json
    ├── spells.json
    ├── items.json
    └── boons.json
```

---

## Technical Notes

- **Pure static site** — no build tools, no backend, no npm. Every page is vanilla HTML + CSS + JavaScript.
- **GitHub API** — character save/load uses the [GitHub Contents API](https://docs.github.com/en/rest/repos/contents) via `fetch()`.
- **Autosave** — the builder autosaves in-progress characters to `localStorage` so work isn't lost on page refresh.
- **Print support** — the character sheet is print-friendly; the nav, sidebar, and tabs hide automatically.
- **Fonts** — loaded from Google Fonts: [Cinzel](https://fonts.google.com/specimen/Cinzel) (headings) and [Crimson Pro](https://fonts.google.com/specimen/Crimson+Pro) (body).

---

*Built for TSR. All game rules and content belong to their respective creators.*
