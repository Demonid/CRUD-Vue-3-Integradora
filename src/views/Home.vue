<!-- src/views/Home.vue -->
<template>
  <div>
    <h1 class="mb-4">Gestión de Usuarios</h1>
    <UserForm @user-added="loadUsers" />
    <UserList :users="users" @user-updated="loadUsers" />
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import UserForm from "../components/UserForm.vue";
import UserList from "../components/UserList.vue";

const users = ref([]);

const loadUsers = () => {
  const stored = localStorage.getItem("users");
  users.value = stored ? JSON.parse(stored) : [];
};

onMounted(() => {
  loadUsers();
});
</script>
