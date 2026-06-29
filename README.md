# TowPro Towing — Business Website

**🚛 24/7 Emergency Towing & Roadside Assistance**

A modern, responsive single-page website for a professional towing business. Built with vanilla HTML, CSS, and JavaScript — no frameworks, no build step.

---

## 📁 Project Structure

```
tow-pro-towing/
├── index.html          # Main page (all sections)
├── css/
│   └── style.css       # Complete stylesheet (responsive)
├── js/
│   └── main.js         # Interactivity & form handling
├── images/             # Image assets (placeholder — add your own)
├── assets/             # Fonts and other static assets
├── .gitignore
└── README.md
```

---

## 🚀 Quick Start

1. **Clone the repo**  
   ```bash
   git clone https://github.com/korbanator8-oss/tow-pro-towing.git
   cd tow-pro-towing
   ```

2. **Open in browser**  
   Just open `index.html` in any browser. No server needed.

   Or use a live server:
   ```bash
   npx live-server
   ```

---

## 🎨 Sections

| Section | Description |
|---------|-------------|
| **Hero** | Full-screen hero with emergency CTA, stats (response time, years exp), and call/quote buttons |
| **Services** | 6-card grid: Emergency Towing, Roadside Assistance, Flatbed Transport, Accident Recovery, Motorcycle Towing, Vehicle Storage |
| **Why Us** | 4-column: Fast Response, Licensed & Insured, Upfront Pricing, 5-Star Service |
| **Service Area** | Coverage list + map placeholder (ready for Google Maps embed) |
| **Contact** | Contact cards (phone, email, address, hours) + quote request form |
| **Footer** | Brand, quick links, services, contact info, social links |

---

## 🔧 Customization Checklist

Before going live, update these:

- [ ] **Phone number** — Replace `(555) 123-4567` everywhere (`index.html`)
- [ ] **Email** — Replace `info@towprotowing.com`
- [ ] **Address** — Replace `123 Tow Yard Lane, Metro City, ST 12345`
- [ ] **Service areas** — Update the cities/highways in the Service Area section
- [ ] **Map** — Replace the map placeholder with an embedded Google Map
- [ ] **Social links** — Update Facebook, Instagram, Google, Yelp URLs
- [ ] **USDOT number** — Replace `USDOT #1234567` in footer with real number
- [ ] **Images** — Add actual photos to `images/` (trucks, team, yard)
- [ ] **Form backend** — Wire up the contact form to a real endpoint (see below)
- [ ] **Domain** — Point your domain to the hosted site
- [ ] **SEO** — Update meta description, add Open Graph tags, sitemap

---

## 📬 Contact Form Backend

The form currently simulates submission. To make it functional:

### Option A: Formspree (simplest)
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```
Remove the JS form handler, Formspree handles the rest.

### Option B: Netlify Forms
Add `netlify` attribute to the form and deploy on Netlify.

### Option C: Custom Backend
Point the fetch in `js/main.js` to your backend API.

---

## 🌐 Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Custom properties, Grid, Flexbox, animations
- **Vanilla JS** — Intersection Observer, smooth scroll, form handling
- **Font Awesome 6** — Icons (CDN)
- **Zero dependencies** — No npm, no webpack, no frameworks

---

## 📱 Browser Support

- Chrome / Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Android Chrome)

---

## 📄 License

Proprietary — All rights reserved. Built for TowPro Towing client.

---

**Built with ❤️ by Kriisko Studios**
