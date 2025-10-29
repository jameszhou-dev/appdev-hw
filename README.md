Portfolio site (HTML + CSS)

This portfolio has been updated to reflect the resume content provided (Education, Technical Skills, Experience, Projects, Leadership). Edit `index.html` to personalize your name, email, and links.

Files:

- `index.html` — main page with semantic sections: header, about, education, skills, experience, projects, leadership, contact, footer.
- `styles.css` — stylesheet with responsive layout, color variables, typography, and component styles.
- `assets/headshot.svg` — placeholder headshot you can replace with a real photo.

How to view locally:

1. Open `index.html` in your browser by double-clicking it, or run a simple local server (recommended):

```bash
# from the project folder
python3 -m http.server 8000
# then open http://localhost:8000 in your browser
```

Replace the headshot:

- Put your photo file into `assets/` (e.g. `assets/me.jpg`) and edit the `src` in `index.html`:
  `<img class="headshot" src="assets/me.jpg" alt="Your headshot">`

Personalization checklist:

- Update the `<h1>` in `index.html` with your real name.
- Replace the email link in the Contact section with your email.
- Add project links or code repos to the Projects section.

If you'd like, I can:

- Replace the placeholder name/email with your real values now.
- Swap the SVG headshot for an uploaded photo and crop/optimize it.
- Add a print stylesheet or a dark-mode toggle.
