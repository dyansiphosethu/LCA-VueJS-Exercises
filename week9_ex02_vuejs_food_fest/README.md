# Cooking Masterclass Catalogue

A responsive Vue.js single-page application for browsing cooking workshops hosted by expert chefs. Users can explore courses, filter by level or availability, and save favourites to a wishlist.

## Screenshot

![App Screenshot](screenshot.png)

## Installation & Running

**Prerequisites:** Node.js ≥ 14 and Vue CLI installed globally.

```bash
# 1. Install dependencies
npm install

# 2. Start the development server
npm run serve
```

The app will be available at `http://localhost:8080`.

## Build for Production

```bash
npm run build
```

## Project Overview

- **Framework:** Vue 3 (Options API)
- **Setup:** Vue CLI
- **Data:** Local static data — no external API
- **Components:**
  - `AppHeader` — sticky header with live wishlist counter
  - `CourseCatalogue` — filtered grid of course cards
  - `CourseCard` — individual course with save/sold-out state
- **Features:**
  - Filter courses by level or availability
  - Save/unsave courses (wishlist count updates in header)
  - Sold Out badge disables the save button
  - Responsive grid layout (mobile + desktop)
