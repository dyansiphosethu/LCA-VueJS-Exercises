<template>
  <div class="filter-bar">
    <div class="filter-bar__group">
      <span class="filter-bar__label">Show</span>
      <button
        v-for="opt in filterOptions"
        :key="opt.value"
        class="filter-bar__btn"
        :class="{ active: activeFilter === opt.value }"
        @click="$emit('update-filter', opt.value)"
      >
        {{ opt.label }}
      </button>
    </div>

    <div class="filter-bar__group">
      <span class="filter-bar__label">Sort by price</span>
      <button
        v-for="opt in sortOptions"
        :key="opt.value"
        class="filter-bar__btn"
        :class="{ active: sortOrder === opt.value }"
        @click="$emit('update-sort', opt.value)"
      >
        {{ opt.label }}
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: "FilterBar",
  props: {
    activeFilter: { type: String, required: true },
    sortOrder: { type: String, required: true },
  },
  emits: ["update-filter", "update-sort"],
  data() {
    return {
      filterOptions: [
        { label: "All tiers", value: "all" },
        { label: "Featured", value: "featured" },
        { label: "My favourites", value: "favourites" },
      ],
      sortOptions: [
        { label: "Default", value: "default" },
        { label: "Low to High", value: "asc" },
        { label: "High to Low", value: "desc" },
      ],
    };
  },
};
</script>

<style scoped>
.filter-bar {
  display: flex;
  flex-wrap: wrap;
  gap: 1.5rem;
  margin-bottom: 2rem;
  align-items: center;
}

.filter-bar__group {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.filter-bar__label {
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--col-muted);
  margin-right: 0.25rem;
}

.filter-bar__btn {
  padding: 0.35rem 0.85rem;
  border-radius: 100px;
  border: 1px solid var(--col-border);
  background: var(--col-surface);
  color: var(--col-muted);
  font-family: "DM Sans", sans-serif;
  font-size: 0.85rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.15s ease;
}

.filter-bar__btn:hover {
  border-color: var(--col-accent);
  color: var(--col-accent);
}

.filter-bar__btn.active {
  background: var(--col-accent);
  border-color: var(--col-accent);
  color: #fff;
}
</style>
