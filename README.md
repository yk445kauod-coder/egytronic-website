# Egytronic — Strategy Before the Pixels

<p align="center"><img src="brand/banner.svg" alt="egytronic website - the Egytronic company site" width="100%"></p>

A modern, AI-first company website built with pure HTML, CSS, and JavaScript. No frameworks, no build tools—just elegant code and smooth animations.

## 🎯 About Egytronic

Egytronic is a movement of Egyptian developers, AI researchers, and product thinkers building sovereign AI solutions for Egypt and the MENA region.

**Our Philosophy:** Strategy Before the Pixels

### Products

- **Egytronic 16-bit** — Egypt's first fine-tuned LLM on HuggingFace (16B parameters)
- **Smartboard AI** — AI-powered classroom whiteboard with intelligent teacher agent
- **Open Research** — Contributing to Egyptian AI sovereignty

## 🚀 Features

- ✨ **Smooth Animations** — Fluid transitions and micro-interactions throughout
- 🎨 **Premium Design** — Dark theme with golden accents and Egyptian vibes
- 📱 **Responsive** — Mobile-first design that works on all devices
- ♿ **Accessible** — Semantic HTML and keyboard navigation
- 🌍 **Bilingual** — English and Arabic support with RTL layout
- ⚡ **Fast** — Single HTML file, zero dependencies, instant load
- 🔄 **Auto-Deploy** — CI/CD pipeline with GitHub Actions

## 📁 Structure

```
.
├── index.html          # Single-file website (all CSS + JS included)
├── README.md          # This file
├── .github/
│   └── workflows/
│       └── deploy.yml # CI/CD workflow for GitHub Pages
└── LICENSE            # MIT License
```

## 🛠️ Development

No build process needed! Just edit `index.html` and open it in your browser.

### Local Development

```bash
# Clone the repository
git clone https://github.com/yk445kauod-coder/egytronic-website.git
cd egytronic-website

# Open in your browser
open index.html
# or
firefox index.html
```

### Customization

All styling is in the `<style>` tag. All interactivity is in the `<script>` tag.

- **Colors:** Edit CSS variables in `:root { --gold, --accent, etc. }`
- **Fonts:** Google Fonts are loaded from CDN
- **Content:** Edit HTML directly in the page sections

## 🚀 Deployment

The website is automatically deployed to GitHub Pages on every push to `main` branch.

**Live URL:** [egytronic-website.pages.dev](https://egytronic-website.pages.dev) (or your custom domain)

### Manual Deployment

```bash
# Push to main branch
git add .
git commit -m "Update website"
git push origin main

# GitHub Actions will automatically build and deploy
```

## 📊 CI/CD Pipeline

This project uses GitHub Actions for continuous integration and deployment:

- **Trigger:** Every push to `main` branch
- **Build:** Validates HTML and assets
- **Deploy:** Automatically publishes to GitHub Pages
- **Status:** Check workflow runs in the Actions tab

## 🎨 Design System

### Color Palette

- **Primary Gold:** `#FFA500`
- **Gold Light:** `#FFD700`
- **Accent Cyan:** `#00FFCC`
- **Deep Dark:** `#07070f`
- **Text Light:** `#ede9e3`

### Typography

- **Display Font:** Space Mono (monospace)
- **Body Font:** Cairo (Arabic support)
- **Letter Spacing:** Generous for premium feel

### Animations

- **Page Transitions:** 400ms fade + slide
- **Element Reveals:** 700ms staggered animations
- **Hover Effects:** 250ms smooth transitions
- **Scroll Tracking:** Progress bar and reveal on scroll

## 📝 License

MIT License — See LICENSE file for details

## 👥 Team

Built by the Egytronic team with obsession for craft and cultural understanding.

**Philosophy:** Every pixel is intentional. Every interaction is purposeful.

---

**Strategy Before the Pixels** 🇪🇬

---

Built by [Egytronic](https://egytronic.pages.dev/) — Youssef Khamis Ibrahim
