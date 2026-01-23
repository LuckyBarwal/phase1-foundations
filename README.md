# Phase 1: The Foundations

This repository contains a simple HTML page demonstrating basic web development concepts, including block-level and inline elements, images, links, lists, and forms.

## Features


## Usage

1. Clone or download the repository.
2. Open `index.html` in your web browser to view the page.

## File Structure


## License

This project is for educational purposes.
# Phase 1: The Foundations

A premium landing page built with **Tailwind CSS** featuring Apple-inspired design, smooth animations, glassmorphism effects, and modern interactions.

## ✨ Features

- **Apple-style Design**: Premium aesthetic with gradient text, glass effects, and smooth transitions
- **Tailwind CSS**: Utility-first CSS framework for rapid, maintainable styling
- **Advanced Animations**: Floating elements, fade-up sequences, smooth hover effects, and glow animations
- **Responsive Design**: Perfectly optimized for mobile, tablet, and desktop
- **Glassmorphism**: Modern glass-effect cards with backdrop blur
- **Smooth Interactions**: Scroll behavior, form feedback, and micro-interactions
- **Dark Theme**: Premium dark UI with gradient accents
- **Accessibility**: Semantic HTML and keyboard-friendly navigation

## 🚀 Features Included

- Hero section with floating gradient background
- Feature cards with hover animations and scale effects
- Product showcase with staggered animations
- Stats section with animated counters
- Contact form with smooth validation feedback
- Sticky navigation with backdrop blur
- Footer with navigation links
- Fully responsive grid layouts
- Custom CSS animations (float, glow, slide-in, fade-up)

## 📦 Tech Stack

- HTML5
- **Tailwind CSS** (via CDN)
- Vanilla JavaScript
- Custom CSS animations

## 🎨 Design Highlights

- **Gradient text** for premium feel (`text-gradient` class)
- **Glass effect** cards with backdrop blur (`glass` class)
- **Floating animations** on hero elements
- **Smooth transitions** throughout (0.3s cubic-bezier easing)
- **Color palette**: Purple to Blue gradients with dark background
- **Typography**: Inter font family for modern aesthetics

## 🌐 Preview

Visit the live site: **https://luckybarwal.github.io/phase1-foundations/**

## 💻 Local Development

```bash
# Navigate to project directory
cd phase1-foundations

# Start a local server
python3 -m http.server 8000

# Open http://localhost:8000 in your browser
```

## 📂 File Structure

- `index.html` — Main page with Tailwind classes and custom animations
- `styles.css` — Legacy stylesheet (mostly for CDN fallback)
- `.github/workflows/deploy.yml` — GitHub Actions workflow for automatic deployment
- `README.md` — Project documentation

## 🔧 Customization

### Colors
Modify the gradient colors in the `<style>` tag within `index.html`:
```html
.hero-gradient { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); }
```

### Animations
Add or modify animations in the custom `@keyframes` section or extend Tailwind config.

### Content
Update text, buttons, and sections directly in the HTML markup using Tailwind utility classes.

## 🚀 Deployment

The project is automatically deployed to GitHub Pages via GitHub Actions:
1. Push to `main` branch
2. GitHub Actions workflow triggers automatically
3. Site updates live at `https://luckybarwal.github.io/phase1-foundations/`

## 📝 Git History

- `feat: add responsive stylesheet with CSS variables and animations`
- `refactor: rebuild index.html with polished landing page layout and interactivity`
- `docs: update README with project overview and setup instructions`
- `ci: add GitHub Actions workflow for automated GitHub Pages deployment`
- `refactor: integrate Tailwind CSS and redesign with Apple-style features and animations`

## 📄 License

This project is for educational and demonstration purposes.

---

**Built with passion** 🎨 using modern web technologies
