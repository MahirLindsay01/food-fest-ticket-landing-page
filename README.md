# Cape Town Food Fest Ticket Landing Page

A premium black-and-gold Vue 3 landing page for Cape Town Food Fest. The app displays ticket tiers dynamically, highlights the featured ticket, lets users favourite ticket options, and includes a Featured Chefs section after the pricing cards.

## Features

- Vue 3 + Vite single-page application
- Reusable `TicketCard` component
- Reusable `ChefCard` component
- Bronze, Silver, and Gold ticket tiers rendered from local data
- Featured Silver tier styling
- Favourite button and live favourite counter
- Sort tickets by price button
- Premium black/gold event theme
- Light/Dark mode toggle
- Featured Chefs section with chef images
- Fully responsive layout

## Featured Chefs

- Gordon Ramsay — Celebrity Headliner
- Jamie Oliver — Special Guest Chef
- Chef Thabo Molefe — South African Cuisine
- Chef Nomsa Dlamini — Pastry Specialist
- Chef Luca Moretti — Italian Cuisine
- Chef Aisha Patel — Fusion Cuisine

## Installation

```bash
npm install
```

## Run the project

```bash
npm run dev
```

Open the local Vite URL shown in your terminal, usually:

```text
http://localhost:5173/
```

## Build for production

```bash
npm run build
```

## Project Structure

```text
food-fest-ticket-landing-page/
├── src/
│   ├── assets/
│   │   ├── style.css
│   │   └── chefs/
│   ├── components/
│   │   ├── TicketCard.vue
│   │   └── ChefCard.vue
│   ├── App.vue
│   └── main.js
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## Screenshot

Add your screenshot here after running the project locally.

```md
![Cape Town Food Fest Screenshot](./screenshot.png)
```
