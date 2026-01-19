# Simplels Mobile Catalog

A mobile-first catalog application for eyelash extension services, designed to provide an app-like experience with smooth navigation, stable layouts, and direct conversion through WhatsApp.

The project focuses on clarity, visual consistency, and usability, ensuring that layout elements such as pricing and call-to-action buttons remain stable across different services.

---

## Features

- Mobile-first interface optimized for real device usage
- Embla Carousel with parallax effect
- Large service images with smooth swipe gestures
- Stable layout with fixed price and CTA positioning
- Direct WhatsApp booking with pre-filled messages
- Desktop-specific layout enhancements via media queries
- Minimalist typography and spacing
- No UI frameworks

---

## Tech Stack

- React (Create React App)
- TypeScript
- Embla Carousel
- React Router
- CSS (custom, no UI frameworks)

---

## Project Structure

src/
├── components/
│ └── CatalogCarousel/
│ ├── CatalogCarousel.tsx
│ ├── catalogCard.css
│ └── embla.css
│
├── img/
│ ├── fox.jpg
│ ├── classic.jpg
│ ├── brazilian.jpg
│ ├── english.jpg
│ ├── mega.jpg
│ ├── brown.jpg
│ ├── egyptian.jpg
│ └── home.jpg
│
├── pages/
│ ├── home.tsx
│ ├── catalog.tsx
│ └── booking.tsx
│
├── App.tsx
├── index.tsx
├── index.css
├── declarations.d.ts

---

## Run the project locally

npm start

## WhatsApp Booking

Each service includes a “Book Now” button that redirects the user to WhatsApp with a pre-filled message indicating interest in the selected procedure. This enables fast, direct, and frictionless contact.

## Design Principles

- Mobile-first, desktop-enhanced
- App-like interaction patterns
- Stable UI elements to avoid layout shifts
- Clear visual hierarchy and spacing
- Minimal and distraction-free interface

## Design Principles

npm run build
