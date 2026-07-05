## The Frontend Odyssey

https://v0-scrollytelling-website-build-henna.vercel.app/

A cinematic, scroll-driven developer story built with modern web technologies. The Frontend Odyssey is an interactive scrollytelling experience that narrates a developer's journey through immersive animations, code snippets, and chapter-based storytelling.


## Features

Scrollytelling narrative — Story unfolds as you scroll, with scroll-triggered animations and section transitions
Live code editor aesthetic — Simulated IDE/terminal UI with typewriter effects and syntax highlighting
Chapter-based structure — Story is broken into acts/chapters for a cinematic flow
Responsive design — Optimized for desktop and mobile viewports
Smooth animations — Framer Motion / CSS-based transitions tied to scroll progress

## Tech Stack
LayerTechnologyFrameworkNext.js (React)StylingTailwind CSSAnimationsFramer MotionDeploymentVercelScaffolded withv0 by Vercel

# Getting Started
Prerequisites

Node.js v18+
npm or yarn

Installation
bashgit clone https://github.com/your-username/frontend-odyssey.git
cd frontend-odyssey
npm install
Development
bashnpm run dev
Open http://localhost:3000 in your browser.
Build for Production
bashnpm run build
npm start
```
##  Project Structure
```
├── app/
│   ├── page.tsx          # Main scrollytelling page
│   └── layout.tsx        # Root layout
├── components/
│   ├── Hero/             # Opening code editor scene
│   ├── Chapter/          # Individual story chapters
│   └── ScrollProgress/   # Scroll tracking components
├── public/               # Static assets
└── tailwind.config.ts


## Design Philosophy
The site draws inspiration from developer culture — code editors, terminal windows, git commands, and React hooks — turning them into visual storytelling devices. The goal is to make a portfolio feel like an experience rather than a resume.


## Deployment
This project is deployed on Vercel. To deploy your own fork:

Push to GitHub
Import the repo at vercel.com
Deploy with zero config (Next.js auto-detected)
