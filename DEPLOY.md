# Deploying the Researchsphere website

The folder `dist/` (inside the zip: the files at the top level) IS the website. No server, database or build step is needed.

## Step 0 – Before you upload (edit `build.py`, CONFIG at the top, then run `python3 build.py`)
- email, phone, domain, site_url   -> replace the [placeholders]
- form_endpoint                     -> see "Make the enquiry form work" below
- whatsapp / booking_url            -> optional buttons
- Team and Portfolio pages          -> replace placeholders with real content
- Policies                          -> have reviewed by a lawyer

## Option A – Netlify (easiest, free)
1. Go to app.netlify.com, sign up, choose "Add new site" -> "Deploy manually".
2. Drag the unzipped site folder onto the page. The site is live on a netlify.app address in under a minute.
3. Site settings -> Domain management -> "Add a custom domain" and follow the DNS steps.
4. HTTPS is enabled automatically.

## Option B – Cloudflare Pages (free)
Workers & Pages -> Create -> Pages -> Upload assets -> upload the folder.

## Option C – Vercel (free)
Import the folder as a project with Framework "Other", no build command, output directory ".".

## Option D – Shared hosting / cPanel (GoDaddy, Hostinger, BigRock...)
1. Open File Manager -> `public_html`.
2. Upload all files from the folder (keep the `assets` folder structure).
3. Visit your domain. Enable the free SSL certificate in the hosting panel.
(`netlify.toml`, `_headers`, `vercel.json` are ignored there. Harmless.)

## Domain and business email
- Buy a domain (.in or .com) from any registrar and point it to the host (Netlify shows the exact records).
- Create business email through Google Workspace or Zoho Mail (free plan available), then put that address in CONFIG.

## Make the enquiry form work (no coding)
1. Create a free form at formspree.io (or getform.io). Copy its endpoint URL.
2. Paste it as `form_endpoint` in build.py, run `python3 build.py`, upload again.
3. Send a test enquiry. Submissions arrive by email.

## After going live
- Test every page on a phone.
- Submit `https://yourdomain/sitemap.xml` in Google Search Console (change `site_url` first).
- Add analytics if wanted (Plausible or Google Analytics).
- Re-upload the folder whenever content changes.

## Launch checklist
[ ] Real email, phone, domain   [ ] Form tested   [ ] Team bios   [ ] Portfolio samples
[ ] Policies reviewed           [ ] Timelines confirmed   [ ] Mobile check   [ ] Search Console
