<script setup>
import { reactive } from "vue";

const emit = defineEmits(["add-session"]);

const form = reactive({
  name: "",
  coach: "",
  date: "",
  time: "",
  capacity: "",
});

const submitForm = () => {
  if (!form.name || !form.coach || !form.date || !form.time || !form.capacity) {
    alert("Please fill in all fields.");
    return;
  }

  if (form.capacity <= 0) {
    alert("Capacity must be greater than 0.");
    return;
  }

  emit("add-session", { ...form });

  form.name = "";
  form.coach = "";
  form.date = "";
  form.time = "";
  form.capacity = "";
};
</script>

<template>
  <form @submit.prevent="submitForm">
    <input v-model="form.name" placeholder="Class Name" />

    <input v-model="form.coach" placeholder="Coach Name" />

    <input v-model="form.date" type="date" />

    <input v-model="form.time" type="time" />

    <input v-model="form.capacity" type="number" placeholder="Capacity" />

    <button>Add Session</button>
  </form>
</template>
