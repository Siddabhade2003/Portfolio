# Siddharth Dabhade — Portfolio Website

A modern, dark-themed, fully responsive personal portfolio website built from
Siddharth Dabhade's resume. Designed to be shared publicly (e.g. linked from
the resume itself) so recruiters/visitors can see full details of his skills,
projects, experience, education, and certifications.

## ✅ Completed Features

- **Hero Section** — animated typing effect cycling through role titles, glowing
  avatar badge with initials "SD", floating skill badges (Java, ReactJS, Spring
  Boot), CTA buttons, and social links.
- **About Me** — summary, animated stat counters (projects, certifications,
  CGPA, internship months), and quick info chips (location, phone, status).
- **Skills** — 8 categorized skill cards: Primary Stack, Backend, Frontend,
  Languages, Mobile, Tools & DevOps, AI Skills, Databases.
- **Work Experience** — timeline card for the Zymo Car Rental internship with
  all bullet achievements.
- **Projects** — 4 featured project cards, each with description, bullet
  highlights, tech-stack tags, and a live "View Code" link to the real GitHub
  repo:
  - [Learning Management System with Compiler](https://github.com/Siddabhade2003/LMS)
  - [Real-Time Chat Application](https://github.com/Siddabhade2003/Chat-App)
  - [Flutter Todo App](https://github.com/Siddabhade2003/Flutter-Assignment)
  - [Notes Management System](https://github.com/Siddabhade2003/Notes-Management-System)
- **Certifications** — 6 certification cards (Udemy, Coursera, UpGrad
  Microsoft, Forage/JPMorgan, Oracle x2).
- **Achievements** — research paper publication, Google Student Ambassador,
  Campus Ambassador, event roles, and conference hosting.
- **Contact** — contact info cards (email, phone, location, GitHub,
  LinkedIn) plus a client-side form that opens the visitor's email client
  pre-filled to Siddharth (`mailto:`), since this is a static site with no
  backend.
- **Resume download button** in the navbar linking to the uploaded PDF
  (`assets/Siddharth_Dabhade_Resume.pdf`).
- Fully responsive layout (desktop + mobile), animated on-scroll reveals
  (AOS library), sticky/blurring navbar with active-link highlighting, and a
  "back to top" button.

## 🌐 Public Entry Points

| Path | Description |
|---|---|
| `/index.html` (root) | Single-page portfolio — all sections accessible via in-page anchors: `#home`, `#about`, `#skills`, `#experience`, `#projects`, `#certifications`, `#contact` |
| `/assets/Siddharth_Dabhade_Resume.pdf` | Downloadable copy of the original resume PDF |

There are no query parameters or API routes — this is a fully static site.

## 🗂️ Project Structure

```
index.html                          Main single-page site
css/style.css                       All custom styling (Tailwind CDN handles utility classes)
js/main.js                          Navbar toggle, typing effect, counters, scroll effects, contact form mailto
assets/Siddharth_Dabhade_Resume.pdf Original resume PDF (linked from the Resume button)
```

## 🧩 Tech Used

- **Tailwind CSS** (CDN) for utility-first styling
- **Custom CSS** (`css/style.css`) for gradients, cards, timeline, animations
- **Font Awesome 6** for icons
- **Google Fonts** (Poppins + Inter)
- **AOS (Animate On Scroll)** library for scroll-reveal animations
- **Vanilla JavaScript** for all interactivity — no framework, no build step

## ✅ Live Links

- **GitHub profile:** `https://github.com/Siddabhade2003`
- **LinkedIn profile:** `https://linkedin.com/in/siddharthdabhade1203`
- Each project's real repo (see Completed Features above)

## 📝 Recent Content Edits

- Removed MCA/education mention from the About section text and the "MCA
  Student" info chip and "CGPA (MCA)" stat card.
- Removed the phone number and phone icon from the hero social row and the
  Contact section (per user request — not to be displayed publicly).
- Removed the location (Thane, Maharashtra) mention from the About section
  text, the location info chip, and the Contact section's location card.

## 🚧 Not Yet Implemented

- Real backend for the contact form (currently opens the visitor's default
  mail app via `mailto:` — a static site cannot send email or store
  submissions server-side)
- Blog / articles section
- Dark/light theme toggle (site is dark-themed only, matching the resume's
  professional tech aesthetic)
- Analytics integration

## 🔜 Recommended Next Steps

1. Replace the placeholder GitHub/LinkedIn URLs and per-project repo links
   with your real ones.
2. Consider adding real screenshots/GIFs of each project inside the project
   cards for more visual proof of work.
3. Publish the site via the **Publish tab** to get a live public URL, then
   add that URL to your resume/LinkedIn/GitHub profile.
4. Optionally connect a form service (e.g. Formspree) if you'd like actual
   form submissions delivered to your inbox instead of relying on `mailto:`.

## 💾 Data Storage

This is a fully static site — no database or Table API is used. All content
is hard-coded in `index.html` based on the resume provided by the user.
