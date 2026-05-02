# 🧩 Vikram Singh — Personal Portfolio

A sleek, interactive personal portfolio website built with **vanilla HTML, CSS, and JavaScript** — no frameworks, no build tools, just pure web tech.

---

## ✨ Features

- **3D Rubik's Cube** — Fully interactive, draggable cube with scramble & solve animations
- **Custom Cursor** — Smooth lagging cursor with hover effects
- **Particle Background** — Animated floating Rubik's-colored particles
- **Typewriter Effect** — Cycling role titles in the hero section
- **Scroll Animations** — Elements animate into view as you scroll
- **Magnetic Buttons** — Buttons subtly attract toward your cursor
- **Animated Stats** — Numbers count up when they enter the viewport
- **Flip Cards** — Project cards reveal details on hover
- **Scroll Progress Bar** — Top-of-page indicator showing read progress
- **Responsive Design** — Mobile-friendly with a hamburger nav menu
- **Contact Form** — Powered by EmailJS (no backend needed)

---

## 🗂️ Project Structure

```
portfolio/
├── index.html        # Main portfolio file (all-in-one)
├── preview.png       # Profile / OG preview image
├── favicon.png       # Browser tab icon
└── README.md         # You are here
```

---

## 🚀 Getting Started

No installation or build step needed. Just open the file in a browser:

```bash
# Clone or download the repo, then:
open index.html
```

Or drag `index.html` into any browser window.

---

## 📬 Setting Up the Contact Form

The contact form uses [EmailJS](https://www.emailjs.com) to send emails without a backend. To make it work:

1. Create a free account at [emailjs.com](https://www.emailjs.com)
2. Add an **Email Service** (Gmail, Outlook, etc.) — note your **Service ID**
3. Create an **Email Template** — note your **Template ID**
4. Copy your **Public Key** from Account → API Keys

Then replace the three placeholders in `index.html`:

```js
// In the <head> script:
emailjs.init({
    publicKey: "YOUR_PUBLIC_KEY",   // ← paste here
});

// In the form submission handler:
emailjs.send(
    'YOUR_SERVICE_ID',              // ← paste here
    'YOUR_TEMPLATE_ID',             // ← paste here
    { ... },
    'YOUR_PUBLIC_KEY'               // ← paste here
)
```

### Recommended EmailJS Template Variables

Your EmailJS template should use these variables:

| Variable      | Description              |
|---------------|--------------------------|
| `{{name}}`    | Sender's name            |
| `{{email}}`   | Sender's email address   |
| `{{subject}}` | Message subject          |
| `{{message}}` | Message body             |

---

## 🎨 Customization Guide

### Personal Details

| What              | Where in `index.html`                          |
|-------------------|------------------------------------------------|
| Your name         | `<title>`, hero `<h1>`, footer, JSON-LD        |
| Profile photo     | `<img src="preview.png" ...>` (×2)             |
| GitHub URL        | Footer GitHub icon `href`                      |
| LinkedIn URL      | Footer LinkedIn icon `href`                    |
| Email address     | Footer email icon `href`                       |
| OG / preview URL  | `<meta property="og:url">` and JSON-LD `"url"` |

### Typewriter Roles

Edit the `words` array in the script:

```js
const words = [
    'Full Stack Developer',
    'Creative Problem Solver',
    'Python Developer',
    // add or remove roles here
];
```

### Stats (About Section)

Change `data-target` values on `.stat-n` elements:

```html
<div class="stat-n" data-target="10">0</div>   <!-- Core Techs -->
<div class="stat-n" data-target="15">0</div>   <!-- Projects   -->
```

### Projects

Each project card is a `.proj` div. Edit the title, tags, description, and link:

```html
<div class="proj-title">Your Project Name</div>
<div class="proj-desc">A short description of what it does.</div>
<a href="https://your-link.com" class="proj-link" target="_blank">View Live →</a>
```

To add a project preview image, set a `background-image` on `.proj-ico`:

```html
<div class="proj-ico" style="background-image: url('your-image.png'); background-size: cover; border-radius: 12px; height: 120px; width: 100%; margin-bottom: 12px;"></div>
```

---

## 🌐 Deploying

### GitHub Pages (Free)

1. Push the files to a GitHub repository
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`

### Vercel (Free, Recommended)

1. Go to [vercel.com](https://vercel.com) and import your GitHub repo
2. No config needed — Vercel detects static HTML automatically
3. Your site will be live at `https://<your-project>.vercel.app`

### Netlify (Free)

Drag and drop your project folder at [netlify.com/drop](https://app.netlify.com/drop) — done in seconds.

---

## 🔗 Links

| Platform | URL |
|----------|-----|
| GitHub   | [github.com/Babamosie333](https://github.com/Babamosie333) |
| LinkedIn | [linkedin.com/in/vikram14052006](https://www.linkedin.com/in/vikram14052006/) |
| Email    | [vikramsingh14052006@gmail.com](mailto:vikramsingh14052006@gmail.com) |

---

## 📄 License

This project is open for personal use and modification. Credit appreciated but not required.

---

<p align="center">Built with ❤️ by <strong>Vikram Singh</strong></p>