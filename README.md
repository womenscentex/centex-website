# Centex 2027 — Website

Static two-page website for the Centex women's college ultimate frisbee tournament,
hosted by UT Austin. Built for GitHub Pages: plain HTML, CSS, and vanilla JS — no
build step required.

---

## Folder Structure

```
centex-website/
├── index.html          # Home page
├── register.html       # Registration guide page
├── css/
│   └── main.css        # All styles (mobile-first, custom properties)
├── img/                # Create this folder and add photos here
│   ├── hero-banner.jpg         # Hero section background (action photo)
│   ├── about-sideline.jpg      # About section team/sideline photo
│   ├── highlight-1.jpg         # Past highlights grid — photo 1
│   ├── highlight-2.jpg         # Past highlights grid — photo 2
│   └── highlight-3.jpg         # Past highlights grid — photo 3
└── README.md           # This file
```

---

## Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `centex-website`).
2. Push this folder as the repo root:
   ```bash
   git init
   git add .
   git commit -m "initial site"
   git remote add origin https://github.com/<your-org>/centex-website.git
   git push -u origin main
   ```
3. In the repo → **Settings → Pages**, set source to `main` branch, `/ (root)`.
4. GitHub will publish the site at `https://<your-org>.github.io/centex-website/`.
5. (Optional) Add a custom domain in Settings → Pages → Custom domain.

> The site uses Google Fonts via `@import` in the CSS — an internet connection is
> required for fonts to load. No other external dependencies.

---

## Pre-Launch Checklist

Work through every item below before the site goes live. Search the source files for
the tag in brackets to find the exact location.

### [PLACEHOLDER] — Copy to write

| # | Location | What's needed |
|---|----------|---------------|
| 1 | `index.html` — About section | 2–3 sentence description of Centex: history, who hosts it, the community vibe, what makes it special |
| 2 | `index.html` — Stats band | Confirm/update the "10+ Years Running" stat with the actual number of Centex editions |
| 3 | `index.html` — Past Highlights | 2–3 sentence history/vibe paragraph: memorable moments, what keeps teams coming back, tournament reputation |
| 4 | `register.html` — FAQ Q1 | Question + answer: when does registration open / what is the interest form deadline |
| 5 | `register.html` — FAQ Q2 | Question + answer: how are teams assigned to competitive vs. recreational tier |
| 6 | `register.html` — FAQ Q3 | Question + answer: what does the $550 bid fee cover |
| 7 | `register.html` — FAQ Q4 | Question + answer: housing and travel resources for out-of-town teams |
| 8 | `register.html` — FAQ Q5 | Question + answer: cancellation and refund policy |

### [PHOTO] — Images to add

All images go in an `img/` folder you create at the project root. Recommended minimum
width 1400px for the hero; 900px for grid photos. Use JPG for photos.

| # | Filename | Description |
|---|----------|-------------|
| 1 | `img/hero-banner.jpg` | Hero banner — action shot from Centex (the player-throwing photo from 2025 is a great fit) |
| 2 | `img/about-sideline.jpg` | About section — team or sideline shot, 4:3 ratio |
| 3 | `img/highlight-1.jpg` | Highlights grid — layout, celebration, or crowd shot |
| 4 | `img/highlight-2.jpg` | Highlights grid — team or field shot |
| 5 | `img/highlight-3.jpg` | Highlights grid — sideline, spirit circle, or off-field moment |

> The hero `<img>` tag has an `onerror` fallback so a gray placeholder renders
> automatically until the real photo is in place. The other photo slots are CSS
> `photo-placeholder` divs — simply replace them with `<img>` tags once photos exist.

### <!-- LINK --> — URLs to fill in

| # | Location | What's needed |
|---|----------|---------------|
| 1 | `index.html` — nav `<head>` | Favicon `<link>` tag once branding assets are ready |
| 2 | `index.html` — nav logo | Replace the `C*` text mark with the real SVG/PNG logo |
| 3 | `register.html` — nav `<head>` | Favicon `<link>` tag (same as above) |
| 4 | `register.html` — nav logo | Same real logo |
| 5 | `register.html` — Step 1 button | Google Form URL for the interest form |
| 6 | `register.html` — Step 3 button | Attendance confirmation form URL |
| 7 | `register.html` — Step 4 button | RecSports payment store URL |
| 8 | `index.html` — footer copyright | Any USAU or UT Athletics links to add (optional) |

---

## Other Notes

- **Fonts**: Architects Daughter (headlines), Caveat (accent/taglines), DM Sans (body).
  All loaded from Google Fonts — no local files needed.
- **No JavaScript frameworks**: the only JS is the mobile nav toggle (≈15 lines).
- **FAQ accordion**: pure CSS `<details>`/`<summary>` — no JS at all.
- **Colors**: all defined as CSS custom properties in `:root` inside `main.css` for
  easy global tweaks.
- **Accessibility**: semantic HTML, `aria-label` attributes on interactive elements,
  decorative images marked `aria-hidden`.
