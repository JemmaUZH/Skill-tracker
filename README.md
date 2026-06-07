[README.md](https://github.com/user-attachments/files/28679579/README.md)
# Skill-tracker# 百小时技能册 · 100-Hour Skill Journal · 100-Stunden-Fertigkeitsbuch

> *Every hour of practice is a brushstroke on the canvas of mastery.*

A beautiful, lightweight skill tracker inspired by the 10,000-hour rule — distilled to a more approachable 100 hours. Built as a single HTML file with no dependencies, no login, no server. Just open and go.

![Monet-inspired UI with soft watercolour tones](preview.png)

---

## Features

- **Hour grid** — click cells to log whole hours visually, one cell at a time
- **Progress tracking** — live progress bar, percentage, and milestone markers (10h / 25h / 50h / 75h / goal)
- **History log** — every session recorded with date, time, and notes
- **Edit anytime** — rename skills, change colour, adjust goal hours
- **Export / Import** — back up your data as JSON, restore on any machine
- **Three languages** — switch between 中文 / English / Deutsch instantly
- **Monet aesthetic** — soft watercolour palette, EB Garamond serif typography, Notion-style layout
- **Zero dependencies** — one `.html` file, works offline, no account needed
- **Auto-save** — data persists in browser localStorage automatically

---

## Getting Started

### Option 1 — Just open it

Download `skill-tracker.html` and double-click. Opens in any browser. Done.

### Option 2 — Pin to Dock on Mac (feels like a native app)

1. Open `skill-tracker.html` in Chrome
2. Move the file somewhere permanent (e.g. `~/Documents/skill-tracker/`)
3. Open **Automator** → New Document → **Application**
4. Search for **Run Shell Script** → drag it in
5. Paste: `open /path/to/your/skill-tracker.html`
6. Save to **Applications** folder
7. It appears in Launchpad and Dock like any other app

### Option 3 — Host on GitHub Pages

1. Fork or upload this repo to GitHub
2. Go to **Settings → Pages → Source: main branch**
3. Your tracker is now live at `https://yourusername.github.io/skill-tracker/skill-tracker.html`

---

## How to Use

| Action | How |
|--------|-----|
| Add a skill | Click **+ New skill** → name, colour, goal hours |
| Log hours | Click a skill row to expand → click grid cells or type hours → add a note → **Log** |
| Log half hours | Use the **+½h** button |
| Edit a skill | Hover over skill name → click the **✎** icon |
| Delete a record | Expand skill → click **×** next to any log entry |
| Back up data | Click **Export backup** → saves a `.json` file |
| Restore data | Click **Import backup** → select your `.json` file |
| Switch language | Click **中 / EN / DE** in the top bar |

---

## Data & Privacy

All data lives in your browser's `localStorage`. Nothing is sent anywhere. To keep your data safe:

- **Don't clear browser data** — this will erase your logs
- **Don't move the HTML file** after you start using it (the storage key is tied to the file path)
- **Export a backup** occasionally, especially before clearing browser cache or switching machines

---

## Tech Stack

| | |
|---|---|
| Language | Vanilla HTML / CSS / JavaScript |
| Fonts | [EB Garamond](https://fonts.google.com/specimen/EB+Garamond) + [Noto Serif SC](https://fonts.google.com/noto/specimen/Noto+Serif+SC) via Google Fonts |
| Storage | Browser `localStorage` |
| Dependencies | None |
| File size | ~25 KB |

---

## Colour Palette

Inspired by Claude Monet's water lily paintings — muted blues, sage greens, dusty mauves, warm ambers.

| Name | Hex |
|------|-----|
| Pond blue | `#4a7d95` |
| Willow green | `#7a9e8a` |
| Mauve | `#b09ab8` |
| Blush terracotta | `#c4876a` |
| Amber wheat | `#c8a86a` |
| Iris blue | `#7b9bb8` |
| Sage | `#9aaa7a` |
| Dusty rose | `#a08090` |

---

## Roadmap

- [ ] Weekly heatmap view
- [ ] Streak counter
- [ ] Dark mode
- [ ] Custom milestone targets
- [ ] CSV export

---

## License

MIT — do whatever you like with it.

---

*Built with Claude. Designed for slow, intentional learning.*
