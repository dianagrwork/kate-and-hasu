# Kate & Hasu Boutique Chiangmai — website concept

A one-page website concept for **Kate & Hasu Boutique Chiangmai**, designed by **DIVANNÉ STUDIO**.

Live preview: `https://<your-username>.github.io/kate-and-hasu/`

## What's inside

```
index.html      the whole site: markup, styles and script in one file
img/            40 hotel photographs, upscaled and sharpened (JPEG)
.nojekyll       tells GitHub Pages to serve the files as they are
```

No build step, no frameworks, no dependencies. Fonts (Geist, Italiana, Pinyon Script) load from Google Fonts.

## Sections

1. Full-screen hero with booking bar
2. About + photo collage
3. Rooms (Double, Twin) with photo sliders
4. Plunge pool
5. The house: rooftop, lounge, dining room, fitness room
6. Breakfast
7. Guest ratings and reviews (Booking.com)
8. Gallery: 40 photos, filters, full-screen viewer
9. Chiang Mai on foot: walking times
10. Book direct form (prepares an email to the front desk)
11. Contact

## Publish on GitHub Pages

1. Create a new **public** repository named `kate-and-hasu`.
2. Upload everything in this folder (drag and drop on github.com → *Add file → Upload files*), including the `img` folder and `.nojekyll`.
3. Open *Settings → Pages*. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then *Save*.
4. After a minute or two the site is live at `https://<your-username>.github.io/kate-and-hasu/`.

## Moving it to the hotel's own domain later

Add a file named `CNAME` containing `kateandhasu.com`, then point the domain's DNS to GitHub Pages
(four A records: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153, and a CNAME for `www`
to `<your-username>.github.io`). In *Settings → Pages* tick **Enforce HTTPS**, which fixes the "Not secure" warning.

## Before launch

- Replace the photos with the hotel's original files for full sharpness (same file names in `img/`).
- Remove the "Website concept by DIVANNÉ STUDIO" ribbon at the top of `index.html`.
- Confirm room rates, walking times and the review excerpts with the hotel.

---
Design & development: DIVANNÉ STUDIO · dianagrwork@gmail.com
