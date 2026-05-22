# Glamour Studio - Salon Website

Where Beauty Meets Perfection. This is a fully responsive, premium single-page salon website built with HTML, CSS, and JavaScript.

## 🌟 Features

- **Fully Responsive Design**: Fluid typography using `clamp()` and adaptive layouts via CSS Grid and Flexbox. Looks perfect on all devices (mobile, tablet, desktop) down to 320px.
- **Modern & Premium UI**: Deep dark background (`#0d0d0d`) with soft pink (`#d4a0c0`) and purple (`#9b59b6`) accent gradients.
- **Smooth Animations**: Includes scroll fade-ups, counter animations, hover glows, and floating rose petals in the hero section.
- **No External Dependencies**: Pure HTML, inline CSS, and Vanilla JavaScript. (Only Google Fonts and Font Awesome are linked via CDN).
- **Zero Horizontal Scroll**: Strict `max-width: 100vw` enforcement to prevent any overflowing content.

## 📂 Sections Included

1. **Top Demo Banner**: Fixed banner with gradient background.
2. **Navbar**: Sticky on scroll with a backdrop blur. Includes a full-screen mobile menu overlay (`≡`).
3. **Hero Section**: Full viewport height, floating petals, and gradient typography.
4. **Statistics**: Overlapping floating card with JS-powered count-up animations.
5. **Services**: Grid view of services with hover lift effects.
6. **About Us**: Split layout detailing the studio's story and features.
7. **Stylist Profiles**: Circular avatars with premium gradient borders.
8. **Pricing Plans**: 3-tier pricing with the "Premium" option highlighted.
9. **Gallery Grid**: 6 placeholder image cards with hover overlay text.
10. **Testimonials**: 3-column grid that automatically transforms into a 3-second auto-sliding carousel on mobile devices.
11. **Booking Form & Contact**: Functional UI for reservations with styled inputs.
12. **Footer**: Social links, quick links, and demo copyright text.

## 🚀 How to Run

Since the application is purely frontend, you have multiple ways to view it:

**Option 1: Direct File Open**
Double-click the `index.html` file to open it directly in your web browser.

**Option 2: Local Server (Recommended for best testing)**
Using Node.js (NPX):
```bash
npx serve
```

Using Python:
```bash
python -m http.server 8000
```

*Then navigate to `http://localhost:3000` (for serve) or `http://localhost:8000` (for Python) in your browser.*

## 🎨 Technologies Used
- HTML5
- CSS3 (Custom Properties, Grid, Flexbox, Animations)
- Vanilla JavaScript (IntersectionObserver, DOM Manipulation)
- [Google Fonts](https://fonts.google.com/) (Cormorant Garamond, Poppins)
- [Font Awesome](https://fontawesome.com/) (Icons)
