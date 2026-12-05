# danish hafid wibisono — portfolio

Live: https://whoami-danish.vercel.app/ (primary) · https://danishxd.github.io/portfolio/ (mirror)

One page, no build step, no framework. HTML, CSS, and vanilla JS.

## Files

- `index.html` — page, styles, and the box interaction
- `assets/danish-1x.webp`, `assets/danish-2x.webp` — transparent cutout
- `assets/danish-1x.png`, `assets/danish-2x.png` — fallback for browsers without WebP
- `assets/fonts/bricolage-grotesque-latin.woff2` — self-hosted variable font
- `DESIGN.md` — palette, type, layout, and box map

## Run locally

```powershell
cd C:\Users\danis\Documents\porto-lagi-aje
python -m http.server 8765
```

Open `http://127.0.0.1:8765/`.

## Deploy to GitHub Pages

1. Create a repository, for example `portfolio`.
2. From this folder:

   ```powershell
   git init
   git branch -M main
   git add .
   git commit -m "portfolio"
   git remote add origin https://github.com/DanishXD/portfolio.git
   git push -u origin main
   ```

3. On GitHub: **Settings → Pages → Build and deployment**.
4. Source: **Deploy from a branch**.
5. Branch: `main`, folder: `/ (root)`. Save.
6. Wait for the Pages build. The site is at `https://danishxd.github.io/portfolio/`.

No build command, no Node version, no server code. The site is relative-path safe,
so it also works in a subfolder.

## Deploy to Vercel

The static folder deploys to the `whoami-danish` project, served at
`https://whoami-danish.vercel.app/`.

```powershell
npx vercel link --yes --project whoami-danish
npx vercel deploy --prod --yes
```

The project is set to framework preset "Other" with no build command, so the
folder is uploaded as static files. Earlier deployments stay available in the
Vercel dashboard for rollback.

## TODO

- [ ] `TODO: konfirmasi` the availability line is still current: "Open to internships and junior roles in AI engineering, machine learning, and cybersecurity."
- [ ] `TODO: konfirmasi` the Kaggle team name and the 0.59583 score can be public.
- [ ] `TODO: konfirmasi` whether to link project titles to their repos. EcoSmart, Football, and Celengan have public links; the others do not.
- [ ] `TODO: konfirmasi` add a CV/PDF link. There is no CV link on the page yet.
- [ ] Add an Open Graph image (1200×630) for link previews. The current preview is text only.
- [ ] Test on a real iPhone (Safari) and with VoiceOver or NVDA.
- [ ] The confidence scores (0.94, 0.91, 0.88, 0.77) are decorative, not measured model outputs. Replace them with real values or keep them as a design device.
- [ ] The cutout source, pipeline, and review screenshots live in `_tools/` and `shots/`. They are ignored by git and are not part of the deploy.

## Content sources

- `C:\Users\danis\Documents\VAULT_OPENCODE\VAULT_OPENCODE`
- `C:\Users\danis\Documents\danish-portfolio\danish-portfolio\lib\data.ts`

No achievement, number, or date was invented for the page.
