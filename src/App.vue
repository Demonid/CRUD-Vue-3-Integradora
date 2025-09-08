<template>
  <div
    class="bg-dark-mode text-light min-vh-100 d-flex justify-content-center pt-5"
  >
    <div
      class="container-lg bg-dark-mode rounded shadow p-4 w-100"
      style="max-width: 900px"
    >
      <router-view />
    </div>
  </div>
</template>

<script setup></script>

<style scoped>
.bg-dark-mode {
  background-color: #1e1e1e; /* Fondo gris oscuro estilo Binance */
  color: #e0e0e0;
}
</style>
