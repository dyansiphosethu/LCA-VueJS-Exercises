<script setup>
import { ref, computed } from "vue";
import AddSessionForm from "./components/AddSessionForm.vue";
import SessionList from "./components/SessionList.vue";

const sessions = ref([]);

const addSession = (session) => {
  sessions.value.push({
    id: Date.now(),
    ...session,
  });
};

const deleteSession = (id) => {
  sessions.value = sessions.value.filter((session) => session.id !== id);
};

const totalSessions = computed(() => sessions.value.length);
</script>

<template>
  <div class="container">
    <h1>FlexZone Fitness Scheduler</h1>

    <AddSessionForm @add-session="addSession" />

    <h2>Total Sessions: {{ totalSessions }}</h2>

    <SessionList :sessions="sessions" @delete-session="deleteSession" />
  </div>
</template>
