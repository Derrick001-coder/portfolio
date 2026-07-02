# Derrick Baragu — Portfolio Website

A five-page static portfolio site: dark theme, glassmorphism cards, terminal-inspired
hero, scroll animations, and a working contact form — no server required.

## Folder structure

```
Portfolio/
├── index.html
├── about.html
├── services.html
├── projects.html
├── contact.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── media/
    ├── profile.jpg      (placeholder — replace with your photo)
    ├── project1.png      (placeholder — replace with a real screenshot)
    ├── project2.png      (placeholder — replace with a real screenshot)
    ├── project3.png      (placeholder — replace with a real screenshot)
    └── cv.pdf            (NOT included — add your CV here)
```

## Running it locally

No build step. Open `index.html` directly in a browser, or for the most accurate
behaviour (some browsers restrict certain features on `file://`), serve it locally:

```bash
cd Portfolio
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Why there's no Node.js backend

The original plan called for a Node/Express backend to handle the contact form
(storing submissions, emailing you, sending an auto thank-you). That only makes
sense if something is actually running that server around the clock — otherwise
it's a folder of code that does nothing. Since you're keeping things static for
now, the contact form instead posts to **Formspree**, a free third-party form
service that does the same two jobs (emails you the submission, can send an
automatic reply to the sender) without you having to host, configure, or pay for
a server.

### Activating the contact form

1. Go to [formspree.io](https://formspree.io) and create a free account.
2. Create a new form. Formspree gives you an endpoint that looks like:
   `https://formspree.io/f/abcdwxyz`
3. Open `contact.html`, find this line:
   ```html
   <form id="contactForm" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
   Replace `YOUR_FORM_ID` with your real ID.
4. In your Formspree dashboard, turn on **"Send confirmation email to submitter"**
   if you want the automatic thank-you email the original brief asked for.
5. Done — submissions will email straight to your inbox, and the page will show
   a "Message sent" confirmation without reloading.

The free Formspree plan is enough for a personal portfolio's volume of messages.
If you ever do get a host (a VPS, Render, Railway, etc.) and want a real custom
backend later, the only thing that changes is the `action` URL and the response
handling in `js/script.js` — the form markup itself doesn't need to change.

## Replacing placeholder content

- **`media/cv.pdf`** — add your actual CV PDF here. The "Download CV" buttons
  on the home and about pages already point to this exact path.
- **`media/profile.jpg`** — replace with a real photo (any image works; the
  filename and aspect ratio are what matter).
- **`media/project1.png` / `project2.png` / `project3.png`** — replace with real
  screenshots of the Real Estate, Forex Journal, and Church Youth projects.
- **`about.html`** — search for `[Placeholder` to find every spot pulled from
  your CV that still needs real content: professional summary, career objective,
  education history, and any prior work experience beyond freelancing/trading.
- **`contact.html`** — replace the placeholder email, Instagram, and GitHub
  links (currently `#` or `[placeholder]`) with your real ones.
- **Social links in the footer** (all five pages) — same GitHub/Instagram/email
  placeholders appear in the footer; update once per file, or do a find-and-replace
  across all five HTML files for the placeholder URL.

## Notes on the build

- All animations respect `prefers-reduced-motion` — they're disabled automatically
  for users who've turned that on at the OS level.
- The typing effect, counters, skill bars, and scroll reveals are all written in
  plain JavaScript (no external animation library), so there's nothing extra to
  install.
- Project filtering on the Projects page is tag-based — add `data-tags="..."` to
  any project card and a matching `data-filter="..."` button to extend it.
- Fonts (Poppins, Inter, JetBrains Mono) and Font Awesome load from CDN, so an
  internet connection is needed for them to display correctly; everything else
  is self-contained.
