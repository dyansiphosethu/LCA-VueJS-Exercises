<template>
  <div class="card">
    <div v-if="!property.available" class="badge">Not Available</div>

    <img :src="property.image" :alt="property.title" />

    <h3>{{ property.title }}</h3>

    <p>{{ property.location }}</p>

    <p>R{{ property.price }}</p>

    <p>{{ property.type }}</p>

    <button @click="$emit('toggle-bookmark', property.id)">
      {{ property.bookmarked ? "★ Saved" : "☆ Save" }}
    </button>
  </div>
</template>

<script>
export default {
  props: {
    property: Object,
  },
};
</script>
