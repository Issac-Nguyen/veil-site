# Static site — privacy + landing

`store/site/` = drop-in static folder. Two files: `index.html`, `privacy.html`. No build step.

## Deploy options (pick one — fastest first)

### A) Netlify Drop (60 seconds, no account needed for trial)
1. Open https://app.netlify.com/drop
2. Drag this folder (`store/site/`) into the page.
3. Get URL like `https://random-name.netlify.app/`. Privacy URL: `<that>/privacy.html`.
4. (Optional) Sign up + claim site to keep it permanent + add custom domain.

### B) GitHub Pages (free, forever, needs git remote)
1. Create empty public repo on GitHub: `veil-site`.
2. From this folder:
   ```sh
   cd store/site
   git init -b main
   git add . && git commit -m "Initial veil site"
   git remote add origin git@github.com:<you>/veil-site.git
   git push -u origin main
   ```
3. GitHub → repo → Settings → Pages → Source: `main` / root → Save.
4. URL: `https://<you>.github.io/veil-site/privacy.html`.

### C) Vercel (free)
1. https://vercel.com/new → import or "Upload" → drag folder.
2. Deploy. URL: `https://<project>.vercel.app/privacy.html`.

### D) Cloudflare Pages
1. https://pages.cloudflare.com/ → Direct Upload → drag folder.
2. URL: `https://<project>.pages.dev/privacy.html`.

## Custom domain (later)

If you own `veil.app`:
- Netlify: Site settings → Domain management → add custom domain → CNAME `veil.app` → `<site>.netlify.app`.
- GitHub Pages: Settings → Pages → Custom domain → enter `veil.app` → DNS A records to GitHub.

## After deploying

1. Copy the privacy URL.
2. Paste into:
   - App Store Connect → App Privacy → Privacy Policy URL
   - Play Console → App content → Privacy policy
3. Update the placeholder `https://veil.app` references in `store/metadata/listing-en.md` if you want the marketing URL to point at the live landing page.
