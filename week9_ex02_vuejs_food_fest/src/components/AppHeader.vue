<template>
  <header class="app-header">
    <div class="header-inner">
      <div class="brand">
        <span class="brand-icon">👨‍🍳</span>
        <span class="brand-name">Cooking <strong>Masterclass</strong></span>
      </div>

      <button class="wishlist-btn" :class="{ 'has-items': wishlistCount > 0 }">
        <span class="wishlist-icon">♡</span>
        <span class="wishlist-label">Saved</span>
        <span class="wishlist-badge" v-if="wishlistCount > 0">{{ wishlistCount }}</span>
      </button>
    </div>
  </header>
</template>

<script>
export default {
  name: "AppHeader",
  props: {
    wishlistCount: {
      type: Number,
      default: 0,
    },
  },
};
</script>

<style scoped>
.app-header {
  background-color: var(--color-dark);
  border-bottom: 3px solid var(--color-accent);
  position: sticky;
  top: 0;
  z-index: 100;
}

.header-inner {
  max-width: 1200px;
  margin: 0 auto;
  padding: 1rem 1.5rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.brand {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  font-family: var(--font-display);
  font-size: 1.25rem;
  color: var(--color-light);
  letter-spacing: 0.01em;
}

.brand-icon {
  font-size: 1.5rem;
}

.brand-name strong {
  color: var(--color-accent);
}

.wishlist-btn {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  background: transparent;
  border: 1.5px solid var(--color-muted);
  color: var(--color-light);
  padding: 0.45rem 1rem;
  border-radius: 999px;
  font-family: var(--font-body);
  font-size: 0.875rem;
  cursor: pointer;
  transition: border-color 0.2s, color 0.2s;
  position: relative;
}

.wishlist-btn.has-items {
  border-color: var(--color-accent);
  color: var(--color-accent);
}

.wishlist-icon {
  font-size: 1rem;
}

.wishlist-badge {
  background: var(--color-accent);
  color: var(--color-dark);
  font-weight: 700;
  font-size: 0.7rem;
  width: 1.2rem;
  height: 1.2rem;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
</style>
