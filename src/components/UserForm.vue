<template>
  <form @submit.prevent="addUser" class="mb-4">
    <div class="row g-2 align-items-end">
      <div class="col-md-4">
        <input
          v-model="name"
          type="text"
          class="form-control bg-dark text-light border-secondary"
          placeholder="Nombre"
          required
        />
      </div>
      <div class="col-md-4">
        <input
          v-model="email"
          type="email"
          class="form-control bg-dark text-light border-secondary"
          placeholder="Correo"
          required
        />
      </div>
      <div class="col-md-4">
        <button class="btn btn-primary w-100" type="submit">
          Agregar Usuario
        </button>
      </div>
    </div>
  </form>
</template>

<script setup>
import { ref } from "vue";
const emit = defineEmits(["user-added"]);

const name = ref("");
const email = ref("");

const addUser = () => {
  const stored = localStorage.getItem("users");
  const users = stored ? JSON.parse(stored) : [];

  users.push({ id: Date.now(), name: name.value, email: email.value });
  localStorage.setItem("users", JSON.stringify(users));

  name.value = "";
  email.value = "";

  emit("user-added");
};
</script>
