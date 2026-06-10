<template>
  <section class="catalogue">
    <div class="catalogue-header">
      <h2 class="catalogue-title">Available Courses</h2>
      <div class="filter-bar">
        <button
          v-for="filter in filters"
          :key="filter"
          class="filter-btn"
          :class="{ active: activeFilter === filter }"
          @click="activeFilter = filter"
        >
          {{ filter }}
        </button>
      </div>
    </div>

    <div class="course-grid">
      <CourseCard
        v-for="course in filteredCourses"
        :key="course.id"
        :course="course"
        :is-saved="savedIds.includes(course.id)"
        @toggle-save="$emit('toggle-save', $event)"
      />
    </div>

    <p class="empty-state" v-if="filteredCourses.length === 0">
      No courses match this filter.
    </p>
  </section>
</template>

<script>
import CourseCard from "./CourseCard.vue";

export default {
  name: "CourseCatalogue",
  components: { CourseCard },
  props: {
    courses: {
      type: Array,
      required: true,
    },
    savedIds: {
      type: Array,
      default: () => [],
    },
  },
  emits: ["toggle-save"],
  data() {
    return {
      activeFilter: "All",
      filters: ["All", "Available", "Beginner", "Intermediate", "Advanced"],
    };
  },
  computed: {
    filteredCourses() {
      if (this.activeFilter === "All") return this.courses;
      if (this.activeFilter === "Available")
        return this.courses.filter((c) => c.available);
      return this.courses.filter((c) => c.level === this.activeFilter);
    },
  },
};
</script>

<style scoped>
.catalogue {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem 1.5rem 4rem;
}

.catalogue-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 1rem;
  margin-bottom: 2rem;
}

.catalogue-title {
  font-family: var(--font-display);
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--color-light);
  margin: 0;
}

.filter-bar {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.filter-btn {
  background: transparent;
  border: 1.5px solid var(--color-border);
  color: var(--color-muted);
  padding: 0.3rem 0.85rem;
  border-radius: 999px;
  font-family: var(--font-body);
  font-size: 0.8rem;
  cursor: pointer;
  transition: border-color 0.15s, color 0.15s;
}

.filter-btn:hover {
  border-color: var(--color-accent);
  color: var(--color-accent);
}

.filter-btn.active {
  background: var(--color-accent);
  border-color: var(--color-accent);
  color: var(--color-dark);
  font-weight: 600;
}

.course-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 1.5rem;
}

.empty-state {
  text-align: center;
  color: var(--color-muted);
  padding: 3rem 0;
  font-style: italic;
}
</style>
