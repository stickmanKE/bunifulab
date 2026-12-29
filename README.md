# Bunifu Lab

Portfolio of Mark Mgharo (Bunifu Lab), Mombasa, Kenya. Live at [bunifulab.vercel.app](https://bunifulab.vercel.app/).

One static page (`index.html`) and an `images` folder. No build step and no dependencies; fonts load from Google Fonts.

## Deploy
- **Vercel:** framework preset "Other", no build command, output directory is the repo root. A push to `main` updates the live site.
- **GitHub Pages:** Settings > Pages > deploy from branch `main`, `/ (root)`.

## Edit
- **A project:** copy an `<article class="job">` block, change its `id`, text, link and picture, then add a matching line to the receipt (`<nav class="tab">`) and raise the total. Add `big` for full width or `third` for a small one.
- **Pictures:** save them in `images` as WebP, 16:10 (for example 1200 x 750), using sample data only.
- **Contact details:** change `CONTACT` near the bottom of `index.html`, and the WhatsApp and email links on the receipt.
- **Link preview:** `images/share.jpg`, 1200 x 630, is what WhatsApp and other apps show when the link is shared.
