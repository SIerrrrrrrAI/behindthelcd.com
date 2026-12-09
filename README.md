# Dark Minimal Line Art Website

Lightweight static website with dark mode (black/grey backgrounds, white text) and simple striking geometric line art.

## Files

- `index.html` — Main page. Edit text content directly in the sections (marked with comments).
- `styles.css` — All styles. Colors are defined in `:root` for easy theming.
- `script.js` — Minimal JavaScript for the mobile menu only.
- `images/` — Simple striking line art assets (geometric patterns and logo).

## How to Edit

1. Open `index.html` in any text editor.
2. Update the text in the About, Interests, and Contact sections.
3. Change navigation links or add new sections as needed.
4. Replace images in the `images/` folder (keep the same filenames or update the `src` attributes).
5. Tweak colors in `styles.css` under `:root`.

## Running Locally

Just open `index.html` in a browser, or serve the folder with any static server:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000

No build tools, no dependencies — fully static and lightweight.

## Contact Form Setup

The contact form is ready and styled. To make it actually send emails:

1. Go to [formspree.io](https://formspree.io) and create a free account.
2. Create a new form and copy the endpoint (it looks like `https://formspree.io/f/xyzabc`).
3. In `index.html`, find the form tag and replace `YOUR_FORM_ID` with your real ID:
   ```html
   <form class="contact-form" action="https://formspree.io/f/xyzabc" method="POST">
   ```
4. Formspree will forward messages to whatever email you verified (set it to ericksierra352@gmail.com).

That’s it — no backend needed. Free tier is enough for a personal site.
