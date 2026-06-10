<template>
  <div id="app">
    <AppHeader :wishlist-count="savedIds.length" />

    <main>
      <div class="hero">
        <p class="hero-eyebrow">Expert-led workshops</p>
        <h1 class="hero-title">Cook with the<br /><em>best in the world.</em></h1>
        <p class="hero-sub">
          Browse {{ courses.length }} hands-on masterclasses across every cuisine and skill level.
        </p>
      </div>

      <CourseCatalogue
        :courses="courses"
        :saved-ids="savedIds"
        @toggle-save="toggleSave"
      />
    </main>
  </div>
</template>

<script>
import AppHeader from "./components/AppHeader.vue";
import CourseCatalogue from "./components/CourseCatalogue.vue";
import { courses } from "./data/courses.js";

export default {
  name: "App",
  components: { AppHeader, CourseCatalogue },
  data() {
    return {
      courses,
      savedIds: [],
    };
  },
  methods: {
    toggleSave(courseId) {
      const index = this.savedIds.indexOf(courseId);
      if (index === -1) {
        this.savedIds.push(courseId);
      } else {
        this.savedIds.splice(index, 1);
      }
    },
  },
};
</script>

<style>
/* ── Design tokens ── */
:root {
  --color-dark: #111318;
  --color-card: #1c1f27;
  --color-image-bg: #22262f;
  --color-border: #2e323d;
  --color-light: #f0f2f5;
  --color-muted: #7a8494;
  --color-accent: #e8a838;
  --color-accent-hover: #f0ba56;
  --color-saved: #3a7d44;

  --font-display: "Georgia", "Times New Roman", serif;
  --font-body: "Inter", "Segoe UI", system-ui, sans-serif;
}

/* ── Reset ── */
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background-color: var(--color-dark);
  color: var(--color-light);
  font-family: var(--font-body);
  -webkit-font-smoothing: antialiased;
  min-height: 100vh;
}

/* ── Hero ── */
.hero {
  max-width: 1200px;
  margin: 0 auto;
  padding: 3.5rem 1.5rem 1rem;
}

.hero-eyebrow {
  font-size: 0.78rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  color: var(--color-accent);
  margin-bottom: 0.75rem;
}

.hero-title {
  font-family: var(--font-display);
  font-size: clamp(2rem, 5vw, 3.2rem);
  font-weight: 700;
  line-height: 1.15;
  color: var(--color-light);
  margin-bottom: 1rem;
}

.hero-title em {
  font-style: italic;
  color: var(--color-accent);
}

.hero-sub {
  font-size: 1rem;
  color: var(--color-muted);
  max-width: 480px;
  line-height: 1.6;
}

/* ── Responsive ── */
@media (max-width: 600px) {
  .hero {
    padding: 2rem 1rem 0.5rem;
  }
}
</style>
