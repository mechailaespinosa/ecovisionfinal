# EcoVision — Website

A static replica of the EcoVision environmental-awareness website (originally
designed in Canva), rebuilt as plain HTML/CSS/JS so it can be hosted anywhere,
including Vercel.

## Structure

```
site/
├── index.html               Home
├── sustainability.html      Environmental issues, forest fires, disasters, marine pollution
├── endangered-species.html  Amur leopard, vaquita, Javan rhinoceros & Saimaa ringed seal
├── protect-nature.html      Ways to Protect Nature
├── save-them.html           Support — "It's never too late to save them"
├── no-planet-b.html         Services — "There is no Planet B"
├── how-to-help.html         How to Help — habits, vision banner, and the petition list
├── contact.html             Contact information
├── styles.css               All styling
├── script.js                Mobile nav toggle
└── images/                  Photos & illustrations used across the site
```

No build step, no dependencies — it's plain HTML/CSS/JS.

## Deploy to Vercel

**Option A — Vercel CLI**
```bash
npm i -g vercel
cd site
vercel
```
Follow the prompts (choose "no framework" / "other" when asked). Vercel will
detect this as a static site automatically because of `vercel.json`.

**Option B — GitHub + Vercel dashboard**
1. Push this `site/` folder to a new GitHub repository.
2. Go to https://vercel.com/new and import the repository.
3. Framework preset: "Other". Build command: none. Output directory: `./`.
4. Deploy.

**Option C — drag and drop**
Go to https://vercel.com/new, and drag the `site` folder directly onto the
page (no CLI or Git required).

## Editing content

Every page is a self-contained HTML file — open any `.html` file and edit the
text directly. Shared look-and-feel lives in `styles.css`. Update the contact
details in `contact.html` if needed, and replace anything in `images/` with
your own assets (keep the same filenames, or update the `src` attributes).
