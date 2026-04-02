# 🚀 Arabinda Mahata — Personal Portfolio Website

> Software Engineer · AI/ML & Computer Vision Specialist · Full Stack Developer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/arabinda-mahata-739416212/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat&logo=github)](https://github.com/ARABINDA10GITHUB)
[![LeetCode](https://img.shields.io/badge/LeetCode-Profile-orange?style=flat&logo=leetcode)](https://leetcode.com/u/I_am_Arabinda/)
[![Kaggle](https://img.shields.io/badge/Kaggle-Profile-20BEFF?style=flat&logo=kaggle)](https://www.kaggle.com/arabindamahata)

---

## 📌 Overview

This is my personal portfolio website — a single-page, fully responsive HTML/CSS/JS application that showcases my skills, work experience, and projects. Built with vanilla HTML, CSS, and JavaScript, with no frameworks required.

**Live Demo:** *(Add your GitHub Pages / Netlify / Vercel link here)*

---

## ✨ Features

- **Animated Hero Section** — Particle.js background with a typed text animation cycling through roles
- **Responsive Design** — Mobile-first layout with hamburger menu navigation
- **AOS Animations** — Scroll-triggered fade-in/slide animations throughout
- **Experience Timeline** — Visual timeline of professional and internship history
- **Projects Showcase** — Cards with tech stacks and direct GitHub links
- **Skill Bars** — Animated proficiency indicators across four skill categories
- **Contact Form** — EmailJS-powered form that sends messages directly to inbox
- **Custom Cursor** — Stylised dual-ring cursor for desktop visitors
- **Smooth Scroll & Active Nav** — Auto-highlights the current section in the navbar
- **Preloader** — Clean spinner on initial page load

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 (CSS Variables, Flexbox, Grid, Animations) |
| Scripting | Vanilla JavaScript (ES6+) |
| Animations | [AOS](https://michalsnik.github.io/aos/) · CSS keyframes |
| Typing Effect | [Typed.js](https://mattboldt.com/demos/typed-js/) |
| Particles | [Particles.js](https://vincentgarreau.com/particles.js/) |
| Email | [EmailJS](https://www.emailjs.com/) |
| Icons | [Font Awesome 6](https://fontawesome.com/) |
| Fonts | Google Fonts — Poppins · Fira Code |

---

## 📁 Project Structure

```
portfolio/
│
├── index.html          # Main portfolio file (single-page application)
├── README.md           # This file
└── images             # (Optional) Add images, resume PDF, etc. he
    └── profile.png
```

> All CSS and JavaScript are embedded directly in `index.html` for zero-dependency deployment.

---

## 🚀 Getting Started

### Option 1 — Open Locally

Just clone the repo and open the HTML file in your browser:

```bash
git clone https://github.com/ARABINDA10GITHUB/<your-repo-name>.git
cd <your-repo-name>
# Open index.html in your browser
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### Option 2 — Deploy on GitHub Pages

1. Push the repo to GitHub.
2. Go to **Settings → Pages**.
3. Set source to `main` branch, `/ (root)`.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

### Option 3 — Deploy on Netlify / Vercel

Drag and drop the folder into [Netlify Drop](https://app.netlify.com/drop) or connect the repo to [Vercel](https://vercel.com/) for instant deployment.

---

## ⚙️ Configuration

### EmailJS Setup

The contact form uses EmailJS. To make it work:

1. Create a free account at [emailjs.com](https://www.emailjs.com/).
2. Create a **Service** and an **Email Template**.
3. Replace the public key in `index.html`:

```js
emailjs.init("YOUR_PUBLIC_KEY");
```

4. Also update the `service_id` and `template_id` values in the form submission handler.

---

## 💼 Projects Featured

| Project | Category | Key Tech |
|---|---|---|
| [ResearchMind AI](https://github.com/ARABINDA10GITHUB/RESEARCHMIND_AI_CHATBOT) | RAG Chatbot | LangChain · Groq LLM · FAISS · ChromaDB · Streamlit |
| [Stock Intelligence Dashboard](https://github.com/ARABINDA10GITHUB/Stock-Intelligence-Dashboard) | Real-time Analytics | FastAPI · Docker · Chart.js · Pandas · Swagger UI |
| [Personal Care Chatbot](https://github.com/ARABINDA10GITHUB/assignment_submission) | Healthcare AI | Flask · Groq LLM · PostgreSQL · Pandas |
| [IoT Automated Vehicle](https://github.com/ARABINDA10GITHUB/College_Final_Year_Project) | Autonomous Robotics | Arduino · C++ · IR/Ultrasonic Sensors |
| MegaMart E-Commerce | Full Stack Platform | MERN Stack · REST APIs |

---

## 🧑‍💻 About Me

I'm a B.Tech (CSE) graduate with a **9.16/10 CGPA**, currently working as a **Software Engineer at Divsoft Solutions India Pvt. Ltd., Kolkata** — building industrial-grade Computer Vision pipelines using Python, OpenCV, CUDA, and cuDNN.

I'm passionate about AI/ML, Image Processing, and LLM-powered applications, and I love bridging cutting-edge research with real-world impact.

📍 Kolkata / Paschim Medinipur, West Bengal, India
📧 mahataarabinda10@gmail.com
🟢 Open to Remote & On-site Opportunities

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

*Designed & built by **Arabinda Mahata** · 2026*
