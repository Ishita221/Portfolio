# Ishita Srimali | Portfolio

Personal portfolio of Ishita Srimali, a Computer Science student in Lucknow who builds full-stack and AI projects, and writes benchmark tasks that evaluate AI coding agents at Handshake AI.

**Live site:** https://portfolio-techies8.vercel.app

![Portfolio preview](screenshot.png)

## What is on the site

- **Hero with a live demo.** An interactive sample run of the RecoverAI payment-recovery agent. Pick a failed payment (UPI timeout, card declined, idle cart) and switch between Gemini reasoning and the rule-based fallback. The cases are scripted and run in the browser, and the real agent's code is linked.
- **Featured projects.** RecoverAI, Urbanlytics and Acadly, each with a short description, the stack, key facts, and live and source links.
- **More projects.** Resume and JD Matcher, the Techfest web experiences (The Descent, Mission Control), Cyborg Builder, and hackathon work (DevMine AI at Smart India Hackathon 2025, SignSync).
- **Experience.** AI Fellow at Handshake AI, with a small before-and-after illustration of how a flaky verifier was fixed, and Campus Ambassador for Techfest, IIT Bombay.
- **About and contact.** Education, skills, certifications, and a copy-email button.

## Tech

Plain HTML, CSS and JavaScript in a single `index.html`. No frameworks and no build step.

- Fonts from Google Fonts (Bricolage Grotesque, Newsreader, JetBrains Mono).
- Illustrations are inline SVG.
- Responsive layout, a skip-to-content link, visible keyboard focus, and reduced-motion support.

## Project structure

```
.
├── index.html       # the whole site (markup, styles, script)
├── photo.jpg        # portrait used in the hero and About section
├── resume.pdf       # file behind the "Resume" buttons
├── screenshot.png   # preview image used in this README
└── README.md
```

## Run locally

No install needed. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy

The site is hosted on Vercel and connected to this repository. Pushing a commit to `main` triggers a new deployment automatically, usually within a minute or two.

## Make changes

- **Photo:** replace `photo.jpg` (a portrait around 4:5 works best). If the file is missing, the site shows an "IS" placeholder.
- **Resume:** replace `resume.pdf`, keeping the same file name.
- **Projects:** each featured project is an `<article class="rec">` block in `index.html`. Copy one and edit the text and links.
- **Email and links:** search for `ishitasrimali@gmail.com` and the LinkedIn and GitHub URLs in `index.html`.

## Contact

- Email: ishitasrimali@gmail.com
- LinkedIn: https://linkedin.com/in/ishita-srimali-726a6b31b
- GitHub: https://github.com/Ishita221
