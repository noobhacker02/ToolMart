# ToolMart

A responsive, Amazon-style storefront front end for power tools and hardware, built with React, Vite and Tailwind CSS.

**Live demo:** https://talhatalha.netlify.app/

![ToolMart homepage](https://github.com/user-attachments/assets/bcc973ae-40d5-4b25-af16-35095e382404)

## Features

This is a static UI showcase. Product data is hard-coded and there is no backend, login or working checkout.

- Header with search box, account menu, cart link and a category bar (Today's Deals, New Arrivals, Best Sellers)
- Dismissable promo bar and a rotating hero banner
- Brand tiles (Bosch, DeWalt, Makita) and category cards
- Product sections with sliding carousels and hover "add to cart" buttons
- "Sign in for recommendations" block and a footer with a newsletter field and social links
- Responsive layout for desktop, tablet and mobile

## Tech stack

[![React](https://img.shields.io/badge/React-20232a?style=flat&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat&logo=netlify&logoColor=white)](https://www.netlify.com/)

React 19, Vite 7, Tailwind CSS 4 (via `@tailwindcss/vite`), Lucide icons, ESLint.

## Project structure

| Path | Purpose |
| --- | --- |
| `src/main.jsx` | Entry point; renders Header, ToolMart, Section1 and Footer |
| `src/Header.jsx` | Top bar, search, account/cart and category navigation |
| `src/ToolMart.jsx` | Promo bar, hero slider, brand and category sections |
| `src/Section1.jsx` | Product carousels and recommendations block |
| `src/Footer.jsx` | Newsletter and footer links |
| `vite.config.js` | Vite config with the React and Tailwind plugins |

## Getting started

Requires [Node.js](https://nodejs.org/) and npm.

```sh
git clone https://github.com/noobhacker02/ToolMart.git
cd ToolMart
npm install
npm run dev
```

The dev server starts at `http://localhost:5173`.

| Script | What it does |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Author

Talha Shaikh - [talhatalha.netlify.app](https://talhatalha.netlify.app/)
