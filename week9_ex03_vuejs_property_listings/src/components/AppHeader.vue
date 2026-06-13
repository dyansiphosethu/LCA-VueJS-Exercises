<template>
  <header>
    <h1>Homes & Beyond</h1>

    <p>Total Properties: {{ totalProperties }}</p>

    <p>Active Listings: {{ activeListings }}</p>
  </header>
</template>

<script>
export default {
  props: {
    totalProperties: Number,
    activeListings: Number,
  },
};
</script>
