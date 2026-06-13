<script setup>
defineProps({
  sessions: Array,
});

const emit = defineEmits(["delete-session"]);
</script>

<template>
  <div>
    <p v-if="sessions.length === 0">No sessions scheduled.</p>

    <TransitionGroup name="session" tag="div">
      <div class="session-card" v-for="session in sessions" :key="session.id">
        <h3>{{ session.name }}</h3>

        <p>Coach: {{ session.coach }}</p>

        <p>Date: {{ session.date }}</p>

        <p>Time: {{ session.time }}</p>

        <p>Capacity: {{ session.capacity }}</p>

        <button @click="emit('delete-session', session.id)">Delete</button>
      </div>
    </TransitionGroup>
  </div>
</template>
