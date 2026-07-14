# InAmigos Foundation — NGO Website

A full website for **InAmigos Foundation**, an NGO running education, health, community and emergency-relief programs — built as part of the InAmigos Foundation internship.

🔗 **Live demo:** _add your deployed link here (e.g. Netlify/GitHub Pages) after deploying_

## Features

- Responsive design (mobile → desktop)
- Program showcase cards (Education, Health, Community, Emergency Relief)
- **Interactive donation form** — quick-select or custom amount, one-time/monthly toggle, program targeting
- **Volunteer registration form** — interest tags, availability, contact details
- Animated, scroll-triggered section reveals
- Impact stories section
- Mobile navigation menu
- Client-side form validation with success confirmation states

## Tech Stack

- HTML5
- CSS3 (custom properties, Grid/Flexbox, no framework)
- Vanilla JavaScript (no dependencies)
- Google Fonts: Fraunces, Work Sans, IBM Plex Mono

## Project Structure

```
inamigos-foundation/
├── index.html      # Single-file site: markup, styles, and script
└── README.md
```

## Run Locally

No build step required — it's a static single HTML file.

```bash
# Option 1: just open it
open index.html

# Option 2: serve it locally
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

Drag-and-drop the folder onto [Netlify Drop](https://app.netlify.com/drop), or enable **GitHub Pages** on this repo (Settings → Pages → Deploy from branch → `main` / root).

## Note

The donation and volunteer forms are front-end demos — they validate and confirm client-side but do not process real payments or send real emails. Wire them to a backend (e.g. Formspree, a Node/Express API, or a payment gateway sandbox) before using in production.

## Author

**Akshay Kumar**
B.Tech CSE (IoT & Blockchain), REVA University
[GitHub](https://github.com/Akshaykumar-28) · [LinkedIn](https://www.linkedin.com/in/akshay-kumar-a76690397)
