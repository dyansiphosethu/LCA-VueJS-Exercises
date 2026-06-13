# Homes & Beyond Property Listings

## Project Overview

Homes & Beyond is a Vue 3 single-page application that displays a collection of short-term rental properties in Cape Town.

Users can:

- View available property listings
- Search properties by title or location
- Sort properties by price
- View property details including image, location, type, and price
- See when a property is unavailable
- Bookmark favourite properties
- View the total number of properties
- View the total number of active listings

This project was built using Vue 3 and Vite.

---

## Technologies Used

- Vue 3
- Vite
- JavaScript
- HTML
- CSS

---

## Features

### Property Listings

Property data is loaded dynamically from a local data file and displayed using reusable Vue components.

### Search Functionality

Users can search properties by:

- Property title
- Property location

### Price Sorting

Users can sort listings by:

- Low to High
- High to Low

### Availability Indicator

Unavailable properties display a "Not Available" badge.

### Bookmark Feature

Users can bookmark properties for quick reference.

### Active Listings Counter

The header dynamically displays the number of currently available properties.

---

## Project Structure

```text
src/
│
├── assets/
│   └── main.css
│
├── components/
│   ├── AppHeader.vue
│   └── PropertyCard.vue
│
├── data/
│   └── properties.js
│
├── App.vue
└── main.js
```

## Screenshot

![Application Screenshot](./screenshot.png)
