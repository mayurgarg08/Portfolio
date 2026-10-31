# Mayur Garg: Developer Portfolio

My personal portfolio website, built with **React**, **Vite** and **Tailwind CSS**. It covers my experience, skills, projects, education and certifications, with a light/dark theme and smooth scroll-reveal animations.

## Sections

- **Hero:** intro, resume download and social links (GitHub, LinkedIn, LeetCode)
- **Tech marquee:** React, Node.js, Express, MongoDB, LangGraph, LangChain, AWS, Docker, Tailwind, Socket.IO, Redux Toolkit, Qdrant
- **About**
- **Experience:** MERN Stack Intern at ConsultIT Technologies (DMS AAROHI NGO portal)
- **Skills:** grouped by category
- **Projects:** each with a live demo and source code link
- **Education & certifications**
- **Contact:** email and social links

## Featured projects

| Project | Description | Links |
| --- | --- | --- |
| CortexAI | Multi-agent AI assistant on microservices (LangGraph, AWS) | [Live](https://mayur-cortexai.online) · [Code](https://github.com/mayurgarg08/Cortex_AI) |
| HireHut | Resume builder + job tracker (MERN, Socket.IO) | [Live](https://mayur-hirehut.netlify.app/) · [Code](https://github.com/mayurgarg08/HireHut) |
| VidChat | Language-exchange chat and video calls (Stream) | [Live](https://mayurvideochat.netlify.app/) · [Frontend](https://github.com/mayurgarg08/VideoChat-frontend) · [Backend](https://github.com/mayurgarg08/VideoChat-backend) |
| VidTube | YouTube clone (YouTube Data API) | [Live](https://myvidtube-live.netlify.app/) · [Code](https://github.com/mayurgarg08/VidTube) |
| AABHAAR Jharkhand | Smart tourism platform | [Live](https://aabhaar-c3xq.vercel.app/) · [Code](https://github.com/mayurgarg08/Aabhaar-Jharkhand) |
| FoodZone | Food ordering app (React, Redux) | [Live](https://capable-crumble-173070.netlify.app/) · [Code](https://github.com/mayurgarg08/FoodZone) |
| Netflix Clone | Streaming UI (Firebase, TMDB) | [Live](https://mgott.netlify.app/login) · [Code](https://github.com/mayurgarg08/Netflix) |

## Features

- Light / dark theme toggle, saved in `localStorage`
- Scroll-reveal animations (IntersectionObserver) and a scroll-aware project showcase
- Infinite tech-stack marquee
- Fully responsive, mobile-first layout
- All content lives in data objects at the top of `App.jsx` (`PROFILE`, `EXPERIENCE`, `SKILL_GROUPS`, `PROJECTS`, and more), so updating it is easy

## Tech stack

React 19 · Vite · Tailwind CSS · Lucide React · React Icons · Google Fonts (Sora, Plus Jakarta Sans, IBM Plex Mono)

## Getting started

```bash
git clone https://github.com/mayurgarg08/Portfolio.git
cd Portfolio
npm install
npm run dev       # http://localhost:5173
```

Build for production:

```bash
npm run build
npm run preview
```

## Customising

Edit the content constants at the top of `src/App.jsx`, and replace the images in `src/assets/` (profile photo and project screenshots).

## Contact

- GitHub: [mayurgarg08](https://github.com/mayurgarg08)
- LinkedIn: [Mayur Garg](https://www.linkedin.com/in/mayur-garg-428a291b4/)
- LeetCode: [mayur_garg05](https://leetcode.com/u/mayur_garg05/)
