<template>
  <div class="app-container text-light bg-dark-mode min-vh-100">
    <router-view />
  </div>
</template>

<script setup></script>

<style scoped>
.bg-dark-mode {
  background-color: #1e1e1e; /* Binance-style dark background */
  color: #e0e0e0;
}
</style>
