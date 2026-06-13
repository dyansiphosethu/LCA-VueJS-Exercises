<template>
  <div class="card" :class="{ 'card--sold-out': course.soldOut }">
    <!-- Accent bar -->
    <div class="card__bar"></div>

    <div class="card__body">
      <!-- Level badge -->
      <span class="badge" :class="`badge--${course.level.toLowerCase()}`">
        {{ course.level }}
      </span>

      <h3 class="card__title">{{ course.title }}</h3>
      <p class="card__chef">with {{ course.chef }}</p>
      <p class="card__desc">{{ course.description }}</p>

      <div class="card__meta">
        <span class="card__duration">⏱ {{ course.duration }}</span>
        <span class="card__price">R{{ course.price.toLocaleString() }}</span>
      </div>

      <button
        class="btn-add"
        :disabled="course.soldOut"
        @click="$emit('add-to-cart', course)"
      >
        {{ course.soldOut ? 'Sold Out' : 'Add to Cart' }}
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CourseCard',
  props: {
    course: {
      type: Object,
      required: true,
    },
  },
  emits: ['add-to-cart'],
}
</script>

<style scoped>
.card {
  background: var(--surface);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  overflow: hidden;
  display: flex;
  flex-direction: column;
  transition: transform 0.18s ease, box-shadow 0.18s ease;
  border: 1px solid var(--border);
}
.card:hover:not(.card--sold-out) {
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(0,0,0,0.11);
}

/* Coloured top bar — signature element */
.card__bar {
  height: 4px;
  background: var(--accent);
}
.card--sold-out .card__bar {
  background: var(--sold-out);
}

.card__body {
  padding: 1.1rem 1.25rem 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  flex: 1;
}

/* Badge */
.badge {
  display: inline-block;
  font-size: 0.68rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  padding: 0.2rem 0.55rem;
  border-radius: 4px;
  align-self: flex-start;
}
.badge--beginner     { background: #EAF4EA; color: #2D7A2D; }
.badge--intermediate { background: #FFF4E0; color: #9A6500; }
.badge--advanced     { background: #FDE8E8; color: #A52020; }

.card__title {
  font-family: var(--font-display);
  font-size: 1.1rem;
  font-weight: 700;
  line-height: 1.3;
  color: var(--text);
}
.card--sold-out .card__title { color: var(--text-muted); }

.card__chef {
  font-size: 0.8rem;
  color: var(--accent-dark);
  font-weight: 500;
}
.card--sold-out .card__chef { color: var(--sold-out); }

.card__desc {
  font-size: 0.85rem;
  color: var(--text-muted);
  line-height: 1.55;
  flex: 1;
}

.card__meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 0.25rem;
}
.card__duration {
  font-size: 0.78rem;
  color: var(--text-muted);
}
.card__price {
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--text);
  font-family: var(--font-display);
}
.card--sold-out .card__price { color: var(--sold-out); }

/* Add to Cart button */
.btn-add {
  margin-top: 0.5rem;
  width: 100%;
  padding: 0.65rem;
  background: var(--accent);
  color: #fff;
  border: none;
  border-radius: var(--radius);
  font-size: 0.88rem;
  font-weight: 600;
  letter-spacing: 0.03em;
  transition: background 0.15s;
}
.btn-add:hover:not(:disabled) { background: var(--accent-dark); }
.btn-add:disabled {
  background: #D6D0C9;
  color: #9A9490;
  cursor: not-allowed;
}
</style>
