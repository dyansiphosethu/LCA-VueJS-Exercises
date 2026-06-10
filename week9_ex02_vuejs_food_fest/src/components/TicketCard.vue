<template>
  <article class="card" :class="{ 'card--featured': ticket.featured }">
    <div class="card__top">
      <div class="card__meta">
        <span v-if="ticket.badge" class="card__badge">{{ ticket.badge }}</span>
        <h2 class="card__tier">{{ ticket.tier }}</h2>
        <p class="card__tagline">{{ ticket.tagline }}</p>
      </div>

      <button
        class="card__fav"
        :class="{ active: isFavourite }"
        :aria-label="
          isFavourite ? 'Remove from favourites' : 'Add to favourites'
        "
        @click="$emit('toggle-favourite')"
      >
        <span class="card__fav-icon">{{ isFavourite ? "♥" : "♡" }}</span>
        <span class="card__fav-label">{{
          isFavourite ? "Saved" : "Save"
        }}</span>
      </button>
    </div>

    <div class="card__price">
      <span class="card__currency">R</span>
      <span class="card__amount">{{ ticket.price.toLocaleString() }}</span>
      <span class="card__per">/ person</span>
    </div>

    <p class="card__description">{{ ticket.description }}</p>

    <ul class="card__benefits">
      <li
        v-for="(benefit, i) in ticket.benefits"
        :key="i"
        class="card__benefit"
      >
        <span class="card__check" aria-hidden="true">✓</span>
        {{ benefit }}
      </li>
    </ul>

    <slot name="cta">
      <button class="card__cta">
        {{ ticket.featured ? "Get Gold Access" : "Choose " + ticket.tier }}
      </button>
    </slot>
  </article>
</template>

<script>
export default {
  name: "TicketCard",
  props: {
    ticket: { type: Object, required: true },
    isFavourite: { type: Boolean, default: false },
  },
  emits: ["toggle-favourite"],
};
</script>

<style scoped>
.card {
  background: var(--col-surface);
  border: 1px solid var(--col-border);
  border-radius: var(--radius);
  padding: 2rem;
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
  position: relative;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.1);
}

.card--featured {
  background: var(--col-featured-bg);
  border-color: var(--col-gold);
  color: var(--col-featured-text);
}

.card--featured::before {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: var(--radius);
  background: radial-gradient(
    ellipse at top right,
    rgba(212, 149, 26, 0.2) 0%,
    transparent 60%
  );
  pointer-events: none;
}

.card__top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 0.5rem;
}

.card__badge {
  display: inline-block;
  background: var(--col-gold);
  color: #1a1208;
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  padding: 0.2rem 0.6rem;
  border-radius: 100px;
  margin-bottom: 0.5rem;
}

.card__tier {
  font-family: "Playfair Display", serif;
  font-size: 1.75rem;
  font-weight: 700;
  line-height: 1;
}

.card__tagline {
  font-size: 0.85rem;
  color: var(--col-muted);
  margin-top: 0.3rem;
}
.card--featured .card__tagline {
  color: rgba(253, 248, 242, 0.6);
}

.card__fav {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.15rem;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.25rem;
  color: var(--col-muted);
  transition:
    color 0.2s ease,
    transform 0.2s ease;
  flex-shrink: 0;
}

.card__fav:hover {
  transform: scale(1.15);
}
.card__fav.active {
  color: var(--col-accent);
}
.card--featured .card__fav.active {
  color: var(--col-featured-accent);
}

.card__fav-icon {
  font-size: 1.4rem;
  line-height: 1;
}
.card__fav-label {
  font-size: 0.65rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.card__price {
  display: flex;
  align-items: baseline;
  gap: 0.2rem;
}

.card__currency {
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--col-accent);
}
.card--featured .card__currency {
  color: var(--col-featured-accent);
}

.card__amount {
  font-family: "Playfair Display", serif;
  font-size: 3rem;
  font-weight: 900;
  line-height: 1;
  letter-spacing: -0.02em;
}

.card__per {
  font-size: 0.85rem;
  color: var(--col-muted);
  margin-left: 0.25rem;
}
.card--featured .card__per {
  color: rgba(253, 248, 242, 0.5);
}

.card__description {
  font-size: 0.9rem;
  line-height: 1.6;
  color: var(--col-muted);
  padding-bottom: 0.5rem;
  border-bottom: 1px solid var(--col-border);
}
.card--featured .card__description {
  color: rgba(253, 248, 242, 0.65);
  border-color: rgba(255, 255, 255, 0.1);
}

.card__benefits {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
  flex: 1;
}

.card__benefit {
  display: flex;
  align-items: flex-start;
  gap: 0.6rem;
  font-size: 0.9rem;
  line-height: 1.4;
}

.card__check {
  color: var(--col-accent);
  font-weight: 700;
  flex-shrink: 0;
  margin-top: 0.05em;
}
.card--featured .card__check {
  color: var(--col-featured-accent);
}

.card__cta {
  width: 100%;
  padding: 0.85rem;
  border-radius: 10px;
  border: 2px solid var(--col-accent);
  background: transparent;
  color: var(--col-accent);
  font-family: "DM Sans", sans-serif;
  font-size: 0.95rem;
  font-weight: 600;
  cursor: pointer;
  letter-spacing: 0.03em;
  transition:
    background 0.2s ease,
    color 0.2s ease,
    transform 0.15s ease;
  margin-top: auto;
}

.card__cta:hover {
  background: var(--col-accent);
  color: #fff;
  transform: translateY(-1px);
}

.card--featured .card__cta {
  border-color: var(--col-featured-accent);
  color: var(--col-featured-accent);
  background: rgba(244, 165, 53, 0.1);
}

.card--featured .card__cta:hover {
  background: var(--col-featured-accent);
  color: #1a1208;
}
</style>
