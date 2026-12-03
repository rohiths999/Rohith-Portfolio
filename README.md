# Rohith Sunil — Portfolio

This is my design portfolio, built with React and Vite. It brings together my projects, photography, videos and blog writing.

## What I wanted to make

I wanted visitors to be able to:

- Learn about me and see selected projects.
- Browse my work, photography, videography and blog.
- View the site on a phone as well as a computer.
- Move between pages using the navigation: **Home, Work, About, Visuals, Blog**.


## Pages

- **Home** — an introduction and selected projects.
- **Work** — project tiles and project detail pages.
- **About** — my background, experience, education and tools.
- **Visuals** — photography and videography.
- **Blog** — articles and project reflections.

Project and article pages have their own routes. The main routes include `/work`, `/about`, `/visuals`, and `/blog`.

## How I organised the code

I used separate React components for the pages and shared parts such as the navigation and footer. Each page has its own CSS, which makes the layout and styles easier to find and update.

- `src/App.jsx` contains the page routes.
- `src/components/` contains shared interface components.
- `src/pages/` contains the main pages.
- `public/assets/` contains images, videos and icons.
- `scripts/publish-ghpages.js` contains the manual publishing script.

## Tools I used

- React and JavaScript for the pages and interactive features.
- React Router for navigation between pages.
- CSS for styling and responsive layouts.
- Vite to run and build the site.
- GitHub Pages for hosting.


## Installation

Install the project dependencies:

Installation – npm install
Run locally – npm run dev
Production build – npm run build


## View the website 

https://rohiths999.github.io/Rohith-Portfolio/
