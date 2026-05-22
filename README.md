# 🏠 Easy Rentals — Property Rental Website

> A fully responsive, multi-page HTML/CSS property rental platform for Bangladesh — featuring property listings, payment integration UI, owner & renter management, and more.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Pages](https://img.shields.io/badge/Pages-11-green)
![Status](https://img.shields.io/badge/Status-Live%20Ready-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📌 Overview

**Easy Rentals** is a property rental web platform built with pure HTML and CSS, designed for the Bangladesh market. It allows users to browse property listings across multiple categories, view owner and renter information, and make payments through popular Bangladeshi payment gateways — all through a clean, professional interface.

This project demonstrates strong front-end fundamentals including responsive layout, fixed navigation, dropdown menus, CSS animations, video hero sections, and modal-style forms using only HTML/CSS (no JavaScript required).

---

## ✨ Features

- 🎬 **Video Hero Section** — Full-screen background video with fade-in animated overlay text
- 🧭 **Fixed Navigation Bar** — Sticky header with dropdown menu for property categories
- 🏘️ **Property Listings** — Separate pages for Family Apartments, Offices, Shops, and Bachelor Rooms
- 👤 **Owner & Renter Pages** — Dedicated management pages for owners and renters
- 💳 **Payment Gateway UI** — Supports bKash, Nagad, Upay, Debit/Credit Card, and Mobile Banking
- 🔐 **Login / Sign Up / Logout** — CSS-only modal forms using `:target` selector
- 📞 **Contact Page** — Multi-branch office details with embedded Google Maps
- ℹ️ **About Page** — Company info, founder, team, goals, and performance stats
- 📱 **Responsive Design** — Mobile-friendly layout using CSS media queries
- 🎨 **Consistent Theming** — Shared `style.css` across all 11 pages

---

## 🗂️ Project Structure

```
myWebsite_Moin/
│
├── Pages/                        # All HTML pages
│   ├── index.html                # Home page with video hero & property cards
│   ├── properties.html           # All properties overview
│   ├── family-apartments.html    # Family apartment listings
│   ├── offices.html              # Office space listings
│   ├── shops.html                # Shop/retail listings
│   ├── bachelor-rooms.html       # Bachelor room listings
│   ├── owners.html               # Property owners page
│   ├── renters.html              # Renters page
│   ├── payment.html              # Payment gateway options
│   ├── contact.html              # Contact & office locations
│   └── about.html                # About the company
│
├── CSS/
│   └── style.css                 # Global shared stylesheet
│
└── Images/                       # All images, icons & video assets
    ├── logo.png
    ├── background_video.mp4
    ├── bkash-logo-png_seeklogo-382709.png
    ├── nagad.png
    ├── Upaylogo.png
    └── ...                       # Property and office photos
```

---

## 📄 Pages Overview

| Page | Description |
|---|---|
| `index.html` | Hero video, featured property cards, Login/Signup forms |
| `properties.html` | Overview of all property categories |
| `family-apartments.html` | Family apartment listings with images |
| `offices.html` | Office space listings |
| `shops.html` | Retail shop listings |
| `bachelor-rooms.html` | Bachelor room listings with photos |
| `owners.html` | Property owner directory |
| `renters.html` | Tenant directory |
| `payment.html` | bKash, Nagad, Upay, Card, Mobile Banking forms |
| `contact.html` | Head office + branch contacts with maps |
| `about.html` | Company story, team, goals, and performance |

---

## 💳 Payment Methods Supported

| Method | Provider |
|---|---|
| Mobile Wallet | bKash |
| Mobile Wallet | Nagad |
| Mobile Wallet | Upay |
| Card | Debit / Credit Card |
| Banking | Mobile Banking |

---

## ⚙️ Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Page structure and semantic layout |
| CSS3 | Styling, animations, responsive design |
| CSS `:target` | Modal forms without JavaScript |
| CSS Flexbox & Grid | Layout system |
| Google Maps Embed | Branch location maps on Contact page |
| MP4 Video | Hero background video |

---

## 🚀 Getting Started

No installation or build tools needed — it's pure HTML/CSS!

### Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/easy-rentals-website.git
   ```

2. **Open the project folder**
   ```
   cd easy-rentals-website/Pages
   ```

3. **Open `index.html` in your browser**
   - Double-click `index.html`, or
   - Right-click → Open with → your browser

That's it — no server, no npm, no setup! ✅

### 🌐 Deploy on GitHub Pages (Free Hosting!)

You can host this website for free using GitHub Pages:

1. Go to your repo on GitHub
2. Click **Settings** → **Pages**
3. Under **Source**, select `main` branch and `/Pages` folder
4. Click **Save** — your site will be live at:
   ```
   https://YOUR_USERNAME.github.io/easy-rentals-website/
   ```

---

## 🎨 Design Highlights

- **Color Scheme** — Deep navy (`#1c1f4a`) with indigo (`#3949ab`) accents and yellow (`rgb(226, 223, 14)`) highlights
- **Typography** — Clean Arial font throughout
- **Animations** — Smooth `fadeIn` hero animation, hover card effects, dropdown transitions
- **Fixed Header & Footer** — Always-visible navigation and footer across all pages
- **Card-based Layout** — Property cards with shadow and hover lift effects

---

## 🔮 Future Improvements

- [ ] Add JavaScript for form validation and dynamic filtering
- [ ] Connect a backend (Node.js / PHP) for real login and data storage
- [ ] Add a search bar for property listings
- [ ] Integrate real Google Maps API keys
- [ ] Add a booking/inquiry form for each property
- [ ] Make the mobile hamburger menu functional with JavaScript

---

## 👨‍💻 Author

**MoinUddin Mahamud**
Built as a front-end web development project showcasing HTML/CSS skills.

> ⭐ If you like this project, give it a star on GitHub!
