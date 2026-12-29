# Bunifu Lab

Portfolio of Mark Mgharo (Bunifu Lab), Mombasa, Kenya. Live at [bunifulab.vercel.app](https://bunifulab.vercel.app/).

The page is a working till. Visitors press what their business needs, a receipt prints, and tearing it off opens WhatsApp with the message filled in.

One static page (`index.html`) and an `images` folder. No build step and no dependencies; fonts load from Google Fonts.

## Deploy
- **Vercel:** framework preset "Other", no build command, output directory is the repo root. A push to `main` updates the live site.
- **GitHub Pages:** Settings > Pages > deploy from branch `main`, `/ (root)`.

## Edit
- **A project:** copy an `<article class="band">` block, change its `id`, text, links, picture and `data-add` name, then add a matching line to the receipt and raise the total. The second class sets the colour (`violet`, `lime`, `wine`, `sky`, `amber`, `night`, `terra`).
- **A till key:** copy a `<button class="key">` and change its text and `data-add`. The receipt and the WhatsApp message pick it up.
- **Pictures:** save them in `images` as WebP, 16:10 (for example 1344 x 840), using sample data only.
- **Contact details:** change `CONTACT` near the bottom of `index.html`, and the WhatsApp and email links in the page.
- **Link preview:** `images/share.jpg`, 1200 x 630, is what WhatsApp and other apps show when the link is shared.
