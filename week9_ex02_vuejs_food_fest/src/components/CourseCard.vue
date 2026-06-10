<template>
  <div class="course-card" :class="{ 'sold-out': !course.available }">
    <div class="card-image">
      <span class="card-emoji">{{ course.image }}</span>
      <span class="sold-out-badge" v-if="!course.available">Sold Out</span>
      <span class="level-tag" :class="course.level.toLowerCase()">{{ course.level }}</span>
    </div>

    <div class="card-body">
      <h3 class="course-title">{{ course.title }}</h3>
      <p class="course-description">{{ course.description }}</p>

      <div class="course-meta">
        <span class="chef-name">{{ course.chef }}</span>
      </div>
    </div>

    <div class="card-footer">
      <span class="course-price">R{{ formattedPrice }}</span>
      <button
        class="save-btn"
        :class="{ saved: isSaved, disabled: !course.available }"
        :disabled="!course.available"
        @click="handleSave"
      >
        <span>{{ saveLabel }}</span>
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: "CourseCard",
  props: {
    course: {
      type: Object,
      required: true,
    },
    isSaved: {
      type: Boolean,
      default: false,
    },
  },
  emits: ["toggle-save"],
  computed: {
    formattedPrice() {
      return this.course.price.toFixed(2);
    },
    saveLabel() {
      if (!this.course.available) return "Unavailable";
      return this.isSaved ? "✓ Saved" : "Save";
    },
  },
  methods: {
    handleSave() {
      if (!this.course.available) return;
      this.$emit("toggle-save", this.course.id);
    },
  },
};
</script>

<style scoped>
.course-card {
  background: var(--color-card);
  border-radius: 12px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  border: 1px solid var(--color-border);
  transition: transform 0.2s, box-shadow 0.2s;
}

.course-card:hover:not(.sold-out) {
  transform: translateY(-4px);
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.18);
}

.course-card.sold-out {
  opacity: 0.6;
}

/* Image area */
.card-image {
  position: relative;
  background: var(--color-image-bg);
  height: 130px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.card-emoji {
  font-size: 3.5rem;
}

.sold-out-badge {
  position: absolute;
  top: 0.6rem;
  left: 0.6rem;
  background: #e53e3e;
  color: #fff;
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  padding: 0.2rem 0.55rem;
  border-radius: 4px;
}

.level-tag {
  position: absolute;
  top: 0.6rem;
  right: 0.6rem;
  font-size: 0.7rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.07em;
  padding: 0.2rem 0.55rem;
  border-radius: 4px;
}

.level-tag.beginner {
  background: #c6f6d5;
  color: #276749;
}
.level-tag.intermediate {
  background: #fef3c7;
  color: #92400e;
}
.level-tag.advanced {
  background: #fee2e2;
  color: #991b1b;
}

/* Body */
.card-body {
  padding: 1rem 1.1rem 0.5rem;
  flex: 1;
}

.course-title {
  font-family: var(--font-display);
  font-size: 1rem;
  font-weight: 700;
  color: var(--color-light);
  margin: 0 0 0.4rem;
  line-height: 1.3;
}

.course-description {
  font-size: 0.82rem;
  color: var(--color-muted);
  margin: 0 0 0.75rem;
  line-height: 1.5;
}

.chef-name {
  font-size: 0.78rem;
  color: var(--color-accent);
  font-style: italic;
}

/* Footer */
.card-footer {
  padding: 0.75rem 1.1rem 1rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-top: 1px solid var(--color-border);
}

.course-price {
  font-family: var(--font-display);
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--color-light);
}

.save-btn {
  background: var(--color-accent);
  color: var(--color-dark);
  border: none;
  padding: 0.4rem 1rem;
  border-radius: 999px;
  font-family: var(--font-body);
  font-size: 0.8rem;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.15s, transform 0.1s;
}

.save-btn:hover:not(.saved):not(.disabled) {
  background: var(--color-accent-hover);
}

.save-btn:active:not(.disabled) {
  transform: scale(0.95);
}

.save-btn.saved {
  background: var(--color-saved);
  color: #fff;
}

.save-btn.disabled {
  background: var(--color-border);
  color: var(--color-muted);
  cursor: not-allowed;
}
</style>
