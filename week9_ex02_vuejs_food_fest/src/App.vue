<template>
  <div :class="['app', { dark: darkMode }]">
    <button
      class="theme-toggle"
      @click="darkMode = !darkMode"
      :aria-label="darkMode ? 'Switch to light mode' : 'Switch to dark mode'"
    >
      {{ darkMode ? "Light" : "Dark" }}
    </button>

    <AppHeader />

    <main class="main">
      <FilterBar
        :active-filter="activeFilter"
        :sort-order="sortOrder"
        @update-filter="activeFilter = $event"
        @update-sort="sortOrder = $event"
      />

      <section class="cards-grid">
        <TicketCard
          v-for="ticket in filteredTickets"
          :key="ticket.id"
          :ticket="ticket"
          :is-favourite="favourites.includes(ticket.id)"
          @toggle-favourite="toggleFavourite(ticket.id)"
        />
      </section>
    </main>

    <footer class="footer">
      <p>© 2025 Cape Town Food Fest · All rights reserved</p>
    </footer>
  </div>
</template>

<script>
import AppHeader from "./components/AppHeader.vue";
import TicketCard from "./components/TicketCard.vue";
import FilterBar from "./components/FilterBar.vue";

export default {
  name: "App",
  components: { AppHeader, TicketCard, FilterBar },

  data() {
    return {
      darkMode: false,
      activeFilter: "all",
      sortOrder: "default",
      favourites: [],
      tickets: [
        {
          id: 1,
          tier: "Bronze",
          price: 250,
          tagline: "Taste the festival",
          description:
            "The perfect entry point to Food Fest. Explore the grounds, sample vendors, and soak in the vibe.",
          featured: false,
          badge: null,
          benefits: [
            "General admission (both days)",
            "Access to all vendor stalls",
            "Festival programme booklet",
            "Entry to live music stages",
          ],
        },
        {
          id: 2,
          tier: "Silver",
          price: 550,
          tagline: "More access, more flavour",
          description:
            "Step up the experience with reserved seating and an exclusive welcome tasting session.",
          featured: false,
          badge: null,
          benefits: [
            "Everything in Bronze",
            "Reserved seating area",
            "Welcome tasting session (Sat)",
            "Complimentary drink on arrival",
            "Early entry (30 min before gates open)",
          ],
        },
        {
          id: 3,
          tier: "Gold",
          price: 1100,
          tagline: "The full Food Fest experience",
          description:
            "For the serious food lover. VIP access, chef meet-and-greets, and an exclusive gala dinner on Saturday night.",
          featured: true,
          badge: "Most Popular",
          benefits: [
            "Everything in Silver",
            "VIP lounge access",
            "Chef meet-and-greet sessions",
            "Saturday gala dinner (seated)",
            "Exclusive gift bag",
            "Priority entry — no queues",
          ],
        },
      ],
    };
  },

  computed: {
    filteredTickets() {
      let list = [...this.tickets];

      if (this.activeFilter === "featured") {
        list = list.filter((t) => t.featured);
      } else if (this.activeFilter === "favourites") {
        list = list.filter((t) => this.favourites.includes(t.id));
      }

      if (this.sortOrder === "asc") list.sort((a, b) => a.price - b.price);
      if (this.sortOrder === "desc") list.sort((a, b) => b.price - a.price);

      return list;
    },
  },

  methods: {
    toggleFavourite(id) {
      const idx = this.favourites.indexOf(id);
      if (idx === -1) {
        this.favourites.push(id);
      } else {
        this.favourites.splice(idx, 1);
      }
    },
  },
};
</script>

<style>
@import url("https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=DM+Sans:wght@400;500;600&display=swap");

*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

:root {
  --col-bg: #fdf8f2;
  --col-surface: #ffffff;
  --col-border: #e8ddd0;
  --col-text: #1a1208;
  --col-muted: #7a6a56;
  --col-accent: #c94f1a;
  --col-gold: #d4951a;
  --col-featured-bg: #1a1208;
  --col-featured-text: #fdf8f2;
  --col-featured-accent: #f4a535;
  --radius: 16px;
  --transition: 0.2s ease;
}

.app.dark {
  --col-bg: #111008;
  --col-surface: #1e1a0e;
  --col-border: #2e2818;
  --col-text: #f5eddf;
  --col-muted: #9e8f78;
  --col-accent: #e8622e;
  --col-featured-bg: #2a2010;
  --col-featured-text: #fdf8f2;
}

body {
  background: var(--col-bg);
  color: var(--col-text);
  font-family: "DM Sans", sans-serif;
}

.app {
  min-height: 100vh;
  background: var(--col-bg);
  color: var(--col-text);
  transition:
    background var(--transition),
    color var(--transition);
  position: relative;
}

.theme-toggle {
  position: fixed;
  top: 1.25rem;
  right: 1.25rem;
  z-index: 100;
  background: var(--col-surface);
  border: 1px solid var(--col-border);
  border-radius: 50%;
  width: 2.5rem;
  height: 2.5rem;
  font-size: 1.1rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: transform var(--transition);
}
.theme-toggle:hover {
  transform: scale(1.1);
}

.main {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem 1.5rem 4rem;
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.5rem;
  align-items: start;
}

.footer {
  text-align: center;
  padding: 2rem;
  font-size: 0.85rem;
  color: var(--col-muted);
  border-top: 1px solid var(--col-border);
}

@media (max-width: 640px) {
  .cards-grid {
    grid-template-columns: 1fr;
  }
}
</style>
