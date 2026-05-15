# Feast on the Clocktower

A companion suite for *Blood on the Clocktower* — Trouble Brewing script.

Two tools in one place:

- **The Tutor's Tome** (`/learn`) — an interactive primer for new players: lessons, the full grimoire of 22 souls, night order, a 10-question quiz, a bluffing walkthrough, and a lexicon of jargon.
- **The Storyteller's Grimoire** (`/grimoire`) — a complete game-running board: circular grimoire layout, role assignment, death shrouds, ghost votes, reminder tokens, private Storyteller notes, the Bluffs panel, and **The Bag** — a balanced setup generator that suggests four-to-five curated, themed character bags for any player count (5–15).

## Project structure

```
feast-on-the-clocktower/
├── index.html      # The landing portal
├── learn.html      # The Tutor's Tome
├── grimoire.html   # The Storyteller's Grimoire
├── vercel.json     # Clean URLs config
├── .gitignore
└── README.md
```

No build step. No dependencies. Pure HTML + CSS + vanilla JS.

## Local development

Open the folder in any web server. For example:

```bash
npx serve .
# or
python3 -m http.server 8000
```

Then visit `http://localhost:8000` (or whatever port the tool reports).

Opening `index.html` directly from your filesystem (`file://`) won't work for the cross-page links since they use absolute paths — always serve via a web server.

## Deploying to Vercel

### Option 1 — Vercel CLI (fastest)

```bash
npx vercel        # preview deploy
npx vercel --prod # production deploy
```

The CLI prompts you to log in via browser, then asks a few setup questions. Accept the defaults.

### Option 2 — GitHub + Vercel dashboard

Once this repo is on GitHub:

1. Go to [vercel.com/new](https://vercel.com/new), sign in with GitHub.
2. Click "Import" on the `feast-on-the-clocktower` repo.
3. Leave all settings at default and click **Deploy**.

Vercel auto-deploys every push to `main`.

### Option 3 — Drag and drop

Go to [vercel.com/new](https://vercel.com/new) and drag this folder into the upload area.

## Custom domain

In your Vercel dashboard → project → Settings → Domains → add your domain. Vercel provides the DNS records to configure with your registrar.

---

Blood on the Clocktower is a game by The Pandemonium Institute. This is an unofficial companion tool.
