# 🏅 Playfast

> Sports activity & event booking platform — Frontend graduation project at **ISET Sfax**, Tunisia.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-blue?style=flat-square)

---

## 📋 Overview

**Playfast** is a sports activity and event booking platform that allows users to discover, filter, and book sports events across Tunisian cities. The project covers the complete frontend of the application, consuming a REST API backend.

---

## ✨ Features

### 🔍 Discovery
- Browse sports events by **city**, **category** (football, tennis, running, swimming…)
- Search bar with real-time filtering (debounced API calls)
- Map integration showing event locations
- Upcoming events timeline view

### 📅 Booking Flow
- Event detail page with schedule, location, and available spots
- Real-time seat availability counter
- User registration & login (token-based with localStorage)
- Booking confirmation with summary page
- My Bookings dashboard with cancellation option

### 📱 UX & Responsive Design
- Mobile-first design — fully responsive on all screen sizes
- Smooth page transitions and micro-animations
- Loading skeletons for API-heavy views
- Accessibility-friendly markup (ARIA labels, keyboard nav)

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5 |
| Styling | CSS3, Tailwind CSS, Bootstrap 5 |
| Logic | Vanilla JavaScript (ES6+) |
| API | REST API (Fetch API / AJAX) |
| Auth | Token-based (localStorage) |
| Tools | Git, Figma, VS Code, Postman |

---

## 🗂️ Project Structure

```
playfast/
├── index.html              # Homepage — event discovery
├── events/
│   ├── index.html          # Events listing
│   └── detail.html         # Event detail + booking
├── auth/
│   ├── login.html
│   └── register.html
├── dashboard/
│   └── bookings.html       # My bookings
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   ├── api.js          # API service layer
│   │   ├── auth.js         # Auth helpers
│   │   ├── events.js       # Event listing logic
│   │   └── booking.js      # Booking flow
│   └── images/
└── tailwind.config.js
```

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/Nour937/playfast.git
cd playfast

# No build step required — open directly in browser
open index.html

# Or serve with a local server (recommended)
npx serve .
# or
python3 -m http.server 8080
```

### Connecting to the API

Edit `assets/js/api.js` and set the base URL:

```javascript
const API_BASE = 'https://your-api-url.com/api';
```

---

## 📸 Pages Preview

| Page | Description |
|------|-------------|
| `/index.html` | Hero + featured events + city selector |
| `/events/index.html` | Full events grid with filters |
| `/events/detail.html` | Event info, map, booking form |
| `/dashboard/bookings.html` | User booking history |

---

## 🎨 Design System

- **Primary color:** `#0d1f35` (Navy)
- **Accent:** `#c9a96e` (Gold)
- **Font:** DM Sans (body) + Playfair Display (headings)
- Figma mockups available in `/design/playfast.fig`

---

## 👨‍💻 Developer

**Nour Mtir** — Frontend Developer  
📧 nourmtir36@gmail.com · [GitHub](https://github.com/Nour937) · [LinkedIn](https://linkedin.com/in/nour-mtir)

> *Graduation project — ISET Sfax, 2023–2024*
