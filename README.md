# 🌍 Youth Forward — Official Website

![Youth Forward](https://img.shields.io/badge/Youth-Forward-1a56db?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Live-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

> **A professional website for Youth Forward — a youth-led initiative driving social change, expanding access to education, and building global engagement among the next generation of leaders.**

🔗 **Live Website:** [shlok926.github.io/youthforward-website](https://shlok926.github.io/youthforward-website)

---

## 📁 Project Structure

```
youthforward/
├── index.html          → Home Page
├── about.html          → About Us
├── mission.html        → Mission & Vision
├── projects.html       → Projects / Initiatives
├── blog.html           → Blog / Articles
├── events.html         → Events / Competitions
├── contact.html        → Contact Page
├── join.html           → Apply / Join Us Form
├── css/
│   └── style.css       → All styles & design system
├── js/
│   └── main.js         → All JavaScript & interactions
└── images/             → Images & assets
```

---

## ✅ Features (Currently Live)

- 🎨 **Modern & Minimalistic Design** — Blue/White professional theme
- 📱 **Fully Responsive** — Works on mobile, tablet & desktop
- ⚡ **Fast Loading** — Pure HTML/CSS/JS, no heavy frameworks
- 🧭 **8 Complete Pages** — Home, About, Mission, Projects, Blog, Events, Contact, Join Us
- 🎯 **Smooth Navigation** — Fixed navbar with active page highlighting
- 📝 **Contact Form** — Working form with success message
- 📋 **Join/Apply Form** — Role selector with 6 membership types
- 🎬 **Animations** — Hero section, scroll effects, hover interactions
- 📣 **Marquee Ticker** — Animated keywords strip
- 🔍 **Basic SEO** — Meta tags, Open Graph, keywords
- 🔒 **HTTPS Secure** — Auto SSL via Netlify
- 🌐 **Social Media Links** — Twitter, Instagram, LinkedIn, YouTube

---

## 🚀 Getting Started

### Run Locally
```bash
# Clone the repository
git clone https://github.com/yourusername/youthforward-website.git

# Open in browser
open index.html
```

### Deploy on GitHub Pages (Free)
1. Push code to GitHub repository
2. Go to **Settings → Pages**
3. Branch → **main** → **/ (root)** → Save
4. ✅ Live at `https://shlok926.github.io/youthforward-website`

### Connect Real Email (Free)
1. Go to [formspree.io](https://formspree.io) → Create account
2. New Form → Copy your Form ID
3. In `contact.html` and `join.html`, update:
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

---

## ✏️ How to Update Content

| What to Change | Where to Edit |
|---|---|
| Page text & content | Open the respective `.html` file |
| Colors & fonts | `css/style.css` → `:root { }` section |
| Navigation links | Each `.html` file → `<nav>` section |
| Footer info | Each `.html` file → `<footer>` section |
| Animations & logic | `js/main.js` |

### Change Theme Colors
Open `css/style.css` and edit the `:root` variables:
```css
:root {
  --navy: #0a1628;   /* Dark background color */
  --blue: #1a56db;   /* Primary accent color */
  --sky:  #3b82f6;   /* Secondary accent color */
}
```

---

## 🔮 Future Scope

### 🛠️ Phase 2 — Core Functionality
- [ ] **Real Email Integration** — Formspree / EmailJS for working contact & join forms
- [ ] **Admin Dashboard** — Simple CMS to update content without touching code
- [ ] **Blog CMS** — Netlify CMS or Contentful to publish/edit articles easily
- [ ] **Member Login System** — Sign up, login, member profiles
- [ ] **Database Integration** — Store member applications & contact form submissions

### 🎨 Phase 3 — Design & UX
- [ ] **Dark Mode Toggle** — Switch between light and dark theme
- [ ] **Custom Logo & Favicon** — Replace placeholder with real branding
- [ ] **Real Photos & Images** — Replace emoji placeholders with actual photos
- [ ] **Loading Animation** — Splash screen on first visit
- [ ] **Page Transition Animations** — Smooth transitions between pages

### 📊 Phase 4 — Advanced Features
- [ ] **Search Functionality** — Search across blog posts and projects
- [ ] **Newsletter Subscription** — Mailchimp integration for email updates
- [ ] **Multi-language Support** — English + regional language options
- [ ] **Google Analytics** — Track visitors and page performance
- [ ] **Donation / Payment Gateway** — Accept online donations (Razorpay/Stripe)
- [ ] **Live Chat Support** — Tawk.to or similar free chat widget

### 🌐 Phase 5 — Platform & Scale
- [ ] **Custom Domain** — `youthforward.org` or similar
- [ ] **PWA (Progressive Web App)** — Installable on mobile like an app
- [ ] **Social Media Auto-post** — Auto share blogs to Twitter/LinkedIn
- [ ] **Event Registration System** — Online event booking & ticketing
- [ ] **Impact Dashboard** — Live stats showing members, countries, projects
- [ ] **Chapter Management System** — Manage local chapters globally

---

## 🛠️ Built With

- **HTML5** — Structure & content
- **CSS3** — Styling, animations, responsive design
- **Vanilla JavaScript** — Interactions & dynamic behavior
- **Google Fonts** — Fraunces (display) + DM Sans (body)
- **Netlify** — Free hosting & deployment

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use and modify.

---

## 🤝 Contributing

Contributions are welcome! If you'd like to add a feature or fix a bug:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📞 Contact

**Youth Forward Global Initiative**
- 🌐 Website: [shlok926.github.io/youthforward-website](https://shlok926.github.io/youthforward-website)
- 📧 Email: hello@youthforward.org
- 🐦 Twitter: @YouthForwardGlobal

---

<p align="center">Built with ❤️ by <strong>Shlok</strong></p>
<p align="center">Powered by Youth. Driven by Purpose.</p>
