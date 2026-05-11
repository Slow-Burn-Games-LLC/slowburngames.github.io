# Slow Burn Games — Website

Static site for [slowburngames.com](https://slowburngames.com).
Hosted on GitHub Pages. No build step required — pure HTML/CSS.

## Pages

| File | URL | Purpose |
|------|-----|---------|
| `index.html` | `/` | Studio landing page |
| `privacy.html` | `/privacy` | Privacy policy (required for App Store) |
| `support.html` | `/support` | Player support + FAQ |

## Deploying to GitHub Pages

### Option A: Dedicated repo (recommended)

1. Create a GitHub repo named `slowburngames.github.io`
   (or any name — you'll enable Pages in settings)
2. Push the contents of this `website/` directory to `main`:
   ```bash
   cd website
   git init
   git remote add origin https://github.com/yourusername/slowburngames.github.io.git
   git add .
   git commit -m "initial site"
   git push -u origin main
   ```
3. GitHub automatically serves `https://yourusername.github.io/slowburngames.github.io`

### Option B: Custom domain

1. Buy `slowburngames.com` at Namecheap, Cloudflare, or similar (~$12/year)
2. In GitHub repo → Settings → Pages → Custom domain → enter `slowburngames.com`
3. At your registrar, add DNS records:
   ```
   A     @    185.199.108.153
   A     @    185.199.109.153
   A     @    185.199.110.153
   A     @    185.199.111.153
   CNAME www  yourusername.github.io.
   ```
4. Wait 10-30 minutes for DNS propagation
5. The `CNAME` file in this directory is already set to `slowburngames.com`

### Update App Store Connect

Once live, update these in App Store Connect:
- **Support URL:** `https://slowburngames.com/support`
- **Marketing URL:** `https://slowburngames.com`

And update the game's privacy policy URL to:
`https://slowburngames.com/privacy`

## Emails to set up

The privacy and support pages reference these email addresses:
- `support@slowburngames.com` — player support
- `privacy@slowburngames.com` — privacy requests

Set up email forwarding at your domain registrar to route these to your
personal email, or use a free Google Workspace trial.
