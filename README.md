# JUST CHILL — Website

A standalone, deployable version of the JUST CHILL companion app — runs
entirely as a static website, no backend required. Ships with Simulation
Mode so it works with zero hardware.

## Run it locally

```bash
npm install
npm run dev
```

Opens at `http://localhost:5173`. Edit `src/App.jsx` and it hot-reloads.

## Deploy it for free (pick one)

### Option A — Vercel (easiest)
1. Go to [vercel.com](https://vercel.com), sign up free (GitHub login works).
2. Push this folder to a GitHub repo (see below), or drag-and-drop the folder
   directly into the Vercel dashboard.
3. Vercel auto-detects Vite. Click **Deploy**. Done — you get a live URL
   like `just-chill.vercel.app` in under a minute.

### Option B — Netlify (also easy, drag-and-drop works without git)
1. Run `npm run build` locally — this creates a `dist/` folder.
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop) and drag the
   `dist/` folder onto the page. It's live immediately at a
   `random-name.netlify.app` URL.
3. To keep it long-term with your own domain, create a free Netlify account
   and connect it to a GitHub repo the same way as Vercel.

### Option C — GitHub Pages (free, tied to a GitHub repo)
```bash
npm install --save-dev gh-pages
```
Add to `package.json` scripts: `"deploy": "vite build && gh-pages -d dist"`
Add `"homepage": "https://<your-username>.github.io/<repo-name>"` at the top level.
Then:
```bash
npm run deploy
```

## Getting it onto GitHub (needed for Option A/C if not drag-and-drop)

```bash
git init
git add .
git commit -m "JUST CHILL website"
gh repo create just-chill-website --public --source=. --push
```
(`gh` is GitHub's CLI — install from [cli.github.com](https://cli.github.com),
or just create the repo manually on github.com and follow its push instructions.)

## Custom domain

Once deployed on Vercel or Netlify, both let you attach a custom domain
(e.g. `justchill.yourcompany.com`) for free under **Project Settings → Domains**
— just point your domain's DNS at the value they give you.

## What's inside

- `src/App.jsx` — the entire app: design tokens, cooling algorithm,
  simulation engine, and all screens (Dashboard, Control, Temperature,
  Battery, Analytics, Alerts, Settings, Profile, Connection, Onboarding).
- Pure React + inline styles — no Tailwind or CSS framework dependency.
- `recharts` for the live temperature graph, `lucide-react` for icons.

## Turning this into a real ESP32-connected app

This build only runs Simulation Mode — browsers can't do Bluetooth Low
Energy the same way native apps can (Web Bluetooth exists but has limited
support and is a different integration path than the mobile app's BLE
layer). For a version that actually talks to a real jacket, use the
React Native / Expo mobile app instead (see the earlier `just-chill-app.zip`
delivered in this conversation) — its `src/services/bleService.ts` is
scaffolded for `react-native-ble-plx` and a real ESP32 device.

If you specifically want browser-based BLE, Web Bluetooth
(`navigator.bluetooth`) works in Chrome/Edge on desktop and Android, but
not Safari/iOS — worth knowing before committing to that path.
