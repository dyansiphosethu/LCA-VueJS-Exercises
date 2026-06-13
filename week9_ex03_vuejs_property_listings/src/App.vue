<template>
  <AppHeader
    :total-properties="properties.length"
    :active-listings="activeListings"
  />

  <input type="text" v-model="searchTerm" placeholder="Search properties..." />

  <select v-model="sortOrder">
    <option value="low-high">Low to High</option>

    <option value="high-low">High to Low</option>
  </select>

  <div class="grid">
    <PropertyCard
      v-for="property in filteredProperties"
      :key="property.id"
      :property="property"
      @toggle-bookmark="toggleBookmark"
    />
  </div>
</template>

<script>
import AppHeader from "./components/AppHeader.vue";
import PropertyCard from "./components/PropertyCard.vue";
import propertiesData from "./data/properties";

export default {
  components: {
    AppHeader,
    PropertyCard,
  },

  data() {
    return {
      searchTerm: "",
      sortOrder: "low-high",
      properties: propertiesData,
    };
  },

  computed: {
    filteredProperties() {
      let filtered = this.properties.filter(
        (property) =>
          property.title
            .toLowerCase()
            .includes(this.searchTerm.toLowerCase()) ||
          property.location
            .toLowerCase()
            .includes(this.searchTerm.toLowerCase()),
      );

      if (this.sortOrder === "low-high") {
        filtered.sort((a, b) => a.price - b.price);
      } else {
        filtered.sort((a, b) => b.price - a.price);
      }

      return filtered;
    },

    activeListings() {
      return this.properties.filter((property) => property.available).length;
    },
  },

  methods: {
    toggleBookmark(id) {
      const property = this.properties.find((property) => property.id === id);

      property.bookmarked = !property.bookmarked;
    },
  },
};
</script>
