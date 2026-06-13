# Cooking Masterclass — Checkout Prototype

A Vue 3 shopping cart prototype built for the Cooking Masterclass brand, simulating a course catalogue, cart management, and live price summary.

## Features

- Browse a catalogue of cooking classes with level badges
- Add classes to cart; sold-out classes are clearly disabled
- Adjust quantities or remove items from the cart
- Live price summary: line totals, subtotal, VAT (15%), and grand total
- Clear Cart button to reset in one action
- Cart persists across page refreshes via `localStorage`
- Responsive two-column layout (stacks on mobile)

## Tech Stack

- **Vue 3** (Composition-ready Options API)
- **Vite** for development and build
- No external UI libraries or packages

## Project Structure

```
src/
├── App.vue                  # Root — holds all cart state
├── main.js
├── assets/
│   └── main.css             # Global design tokens & reset
└── components/
    ├── CourseCard.vue        # Individual course card (catalogue)
    ├── CartPanel.vue         # Cart sidebar with price summary
    └── CartItem.vue          # Single cart row with stepper
```

## Installation & Running

```bash
# 1. Install dependencies
npm install

# 2. Start the development server
npm run dev
```

Then open [http://localhost:5173](http://localhost:5173) in your browser.

## Screenshot

![Checkout interface](./screenshot.png)

## Author

Siphosethu Dyan
LCA Frontend Web Development — Week 9, Exercise 05
