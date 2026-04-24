# Matt's Volunteer Recognition Award ✦

A handcrafted, single-file interactive award site — built to celebrate a volunteer at the Santa Clara County Parks Annual Recognition Event. Features an animated hero, a downloadable certificate, a scroll-driven photo narrative, a "Why Matt is One of a Kind" section, and a full photo gallery with lightbox.

No framework, no build step — pure HTML, CSS, and vanilla JS in one file.

---

## Running Locally

Double-click `index.html` — it opens directly in any modern browser.

For best results (fonts, lazy images), serve from a local server:

```bash
# Python (built-in, zero install)
cd matt-award
python3 -m http.server 8080
# then open http://localhost:8080

# Node (via npx)
npx serve .
```

---

## Customising for Someone Else

Everything is in `index.html`. Key landmarks to search for:

| What to change | Search for |
|---|---|
| Recipient name | `Matt Murphy` / `hero-name-script` |
| Hero tagline | `"For someone who shows up"` |
| Certificate dedication text | `cert-dedication` |
| "Why" cards | `why-card` |
| Signature | `ur lover aka veeksha` |
| Event date | `April 25, 2026` |
| Photo list (gallery + narrative) | `const PHOTOS = [` |

### Adding / swapping photos

Put JPG files in `photos/` then add their paths to the `PHOTOS` array in `index.html`:

```javascript
const PHOTOS = [
  "photos/your-photo.jpg",
  "photos/another.jpg",
];
```

The gallery, lightbox, and photo interludes all read from this array.

> **iPhone photos:** Convert HEIC → JPG first.  
> Mac: select files in Finder → right-click → Quick Actions → Convert Image.

---

## Features

- **Animated hero** with starfield canvas, script-font name, and confetti burst
- **Certificate** — downloadable as PNG (via html2canvas) and printable
- **Scroll narrative** — full-viewport chapters with image + quote, revealed on scroll
- **Gallery** — auto-built square grid with lightbox and keyboard navigation
- **Ambient music** — generative A-major chord via Web Audio API (no audio file needed)
- **3D certificate tilt** — mouse-tracking perspective effect

---

## File Structure

```
matt-award/
├── index.html        ← entire site (HTML + CSS + JS)
├── README.md
├── .gitignore
└── photos/           ← JPG assets (add your own; see above)
```

> **Note on photos:** The `photos/` directory in this repo contains personal images specific to this instance of the site. If you're forking this as a template, replace or clear the `photos/` folder and update the `PHOTOS` array in `index.html`.

---

## Dependencies (CDN, no install)

| Library | Use |
|---|---|
| [canvas-confetti](https://github.com/catdad/canvas-confetti) | Confetti burst |
| [html2canvas](https://html2canvas.hertzen.com/) | Certificate PNG download |
| Google Fonts — Playfair Display, Cormorant Garamond, Great Vibes, Lato | Typography |

---

## License

MIT — feel free to fork and personalise for your own someone special.
