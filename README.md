# DATHEON Internship — Four Completed Projects

This repository contains four independent browser-based projects prepared against the DATHEON Full Stack Web Development Internship task pack.

## Project structure

- `Task-1-Portfolio/` — Personal developer portfolio with responsive layout, smooth in-page navigation, project showcase and persistent dark/light theme toggle.
- `Task-2-Task-Manager/` — Task CRUD application with categories, due dates, completion status, filters and `localStorage` persistence.
- `Task-3-Weather-App/` — City-search weather dashboard with current telemetry, weather icons, loading/error states and five-day forecast using the Open-Meteo geocoding and forecast APIs.
- `Task-4-E Commerce Product Catalog & Interactive Shopping Cart/` — Manage complex component state, quantity math, and slide-out checkout drawers

## Run locally

No build tools or package installation are required. Open the relevant `index.html` file in a modern browser. For best results, serve the repository through a local web server (for example, VS Code Live Server) because browser permissions and API requests can vary when opening files directly.

## Deploy

Each project can be deployed as a static site using GitHub Pages, Netlify or Vercel. Deploy the repository root if you want the portfolio's relative project links to work, or deploy each folder separately and update the project links in the portfolio.

## APIs and storage

- Task Manager stores tasks in browser `localStorage`; tasks remain in the same browser profile on that device.
- Weather App uses the public Open-Meteo Geocoding API and Forecast API. No API key is required. An internet connection is required. Browser geolocation requires user permission and a secure context (HTTPS or localhost).
- Portfolio stores the selected colour theme in `localStorage`.

## Before publishing

1. Replace the portfolio's placeholder email address in `Task-1-Portfolio/index.html` with your real public contact address, or remove the email button.
2. Review the portfolio content and add links to your own GitHub and LinkedIn profiles if desired.
3. Test all three projects in a modern browser and publish the live URLs.
4. Add at least one more completed task: the DATHEON task pack requires at least four of eight tasks for certification.

## Technologies

HTML5, CSS3, vanilla JavaScript (ES6+), browser localStorage, Fetch API, Open-Meteo APIs, responsive CSS Grid and Flexbox.
