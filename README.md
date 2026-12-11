# GraamBank — Rural Digital Banking Concept

GraamBank is a **mock / concept prototype**, not a real banking product. There is no backend,
no real money, no real accounts, and no connection to any bank, UPI network, or government
database. Every balance, transaction, agent, loan score and SHG member is simulated data,
generated to demonstrate a product idea for rural financial inclusion. All state lives only
in your own browser's `localStorage` — nothing is sent anywhere.

## Quick start (2 steps)

```bash
git clone https://github.com/Shan0025-bit/Banking-application.git
cd Banking-application
```

Then just **double-click `index.html`** — it opens straight in your default browser. That's it.
No `npm install`, no build step, no server, no API keys. Everything here is plain HTML/CSS/JS.

| Want to... | Open this file |
|---|---|
| Try the app | `index.html` |
| See the marketing/landing page | `website.html` |
| Get the slide deck | `GraamBank-Pitch-Deck.pptx` |

> If double-clicking opens the file in a code editor instead of a browser, right-click the
> file → **Open with** → choose Chrome or Edge.

## What's in this repo

| File / folder | What it is |
|---|---|
| `index.html` | The main interactive app — a phone-shaped banking app simulator (balance, send money, agent cash-in/out, micro-loans, a self-help-group ledger, savings goals, a voice assistant, and a basic-phone USSD mode). **Bilingual: English and ಕನ್ನಡ (Kannada)** — switch on the language screen; selection is remembered. |
| `website.html` | A desktop marketing/landing page for the product, with screenshots and a walkthrough of every feature. |
| `GraamBank-Pitch-Deck.pptx` | A downloadable PowerPoint pitch deck, built from the same screenshots and brand. |
| `img/` | Screenshots used by `website.html`. |
| `deck-assets/` | Source files used to build the pitch deck (slide HTML, CSS, and the master screenshots) — kept for reference. |

## Running it locally — in detail

No build step, no server, no dependencies.

1. **Clone or download** this repo (green **Code** button on GitHub → "Download ZIP" works too
   if you don't have `git`).
2. Open `index.html` or `website.html` directly:
   - Double-click it, **or**
   - Right-click → **Open with** → your browser of choice, **or**
   - Drag the file into an open browser window.

Both pages are fully static (no network calls except for fonts/icons from a CDN), so opening
them straight from disk via the `file://` path works the same as hosting them anywhere.

**Use Chrome or Edge, not Firefox or Safari**, if you want to try the camera (account opening)
and voice features — see below.

### Camera & voice features need a secure context
Two features in `index.html` use **real** browser hardware, not a simulation:
- **Opening an account** uses your real camera (`getUserMedia`) to capture a photo.
- **Voice payments** and the **Saathi chat mic** use your real microphone and the browser's
  speech-recognition engine.

Browsers only allow camera/microphone access on a *secure context*: `https://`, `localhost`,
or sometimes plain `file://` in Chrome/Edge. If you open `index.html` straight from disk and
your browser blocks it, the app shows an honest message and lets you "Skip verification (demo)"
or switch to typing instead — it never fakes success. For guaranteed camera/mic access, run a
tiny local server instead of opening the file directly, e.g.:
```bash
# Python 3
python -m http.server 8000
# then open http://localhost:8000/index.html
```

### Trying the bilingual support
On the app's language screen, tap **English** or **ಕನ್ನಡ** — the whole app (buttons, screen
titles, the Saathi voice-assistant chat, and the `*123#` basic-phone menu) switches language
immediately, and your choice is remembered on reload. Hindi and Tamil are shown on the picker
as a preview of what's planned next; tapping them currently shows a "coming soon" message
rather than switching the app, since only English and Kannada are fully wired up right now.

### Resetting the demo data
The app stores its state in your browser under the key `graambank_state_v3`. To reset it to
the original starting balance and transactions, open your browser's developer console on the
page (F12) and run:
```js
localStorage.removeItem('graambank_state_v3'); location.reload();
```

## Getting the pitch deck

The deck is a real, standalone `.pptx` file at the root of this repo: **`GraamBank-Pitch-Deck.pptx`**.

- **From a clone:** just open it — it's a normal PowerPoint file, no special viewer needed.
- **Without cloning:** download it directly from GitHub:
  https://raw.githubusercontent.com/Shan0025-bit/Banking-application/main/GraamBank-Pitch-Deck.pptx
  (right-click that link → "Save link as…" if your browser tries to preview it inline instead
  of downloading).
- **To open it** you need PowerPoint, LibreOffice Impress, or Google Slides (File → Open →
  Upload). If it opens blank or won't open at all, re-download it rather than opening a cached
  copy — a partial/interrupted download is the most common cause of a `.pptx` that "won't open."

A web version of the same deck (viewable without PowerPoint) is linked below.

## Opening it as a Claude artifact

This project is also published as a set of Claude artifacts. **These links are currently
private to the account that created them** — if you hit a sign-in page, that's why; it isn't
a bug. Use the GitHub repo above for a version anyone can open without signing in.

- **App demo:** https://claude.ai/artifact/UjxFB7qq57MgCEz3JXfyki
- **Marketing website:** https://claude.ai/artifact/7nv9k3HiL69ePRQWoeK1aN
- **Pitch deck (web version):** https://claude.ai/artifact/9r1Z3yHpm3bKjH3MycnMfc

If you'd like to publish your own copy of `index.html` or `website.html` as a new Claude
artifact (for example, after making edits), ask Claude to "publish this file as an artifact"
with the file open or attached — no separate hosting or deployment is required.

## Tech notes

- Single-file HTML/CSS/JS per page, no framework, no build tooling.
- Fonts: Fraunces (headings), Plus Jakarta Sans (body), Noto Sans Devanagari and Noto Sans
  Kannada (for Hindi/Kannada script), all loaded from Google Fonts. Icons from Font Awesome.
- State persistence: `localStorage` only — refreshing the page keeps your demo balance and
  transaction history; clearing site data resets it.
