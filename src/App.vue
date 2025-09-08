<template>
  <div class="bg-dark-mode text-light min-vh-100 d-flex flex-column">
    <!-- NAVBAR -->
    <nav
      class="navbar navbar-expand-lg navbar-dark bg-dark border-bottom border-secondary"
    >
      <div class="container-lg">
        <router-link class="navbar-brand" to="/">CRUD Vue</router-link>
        <button
          class="navbar-toggler"
          type="button"
          data-bs-toggle="collapse"
          data-bs-target="#navbarNav"
        >
          <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
          <ul class="navbar-nav ms-auto">
            <li class="nav-item">
              <router-link class="nav-link" to="/">Inicio</router-link>
            </li>
            <li class="nav-item">
              <router-link class="nav-link" to="/about">Acerca de</router-link>
            </li>
          </ul>
        </div>
      </div>
    </nav>

    <!-- CONTENIDO -->
    <div class="flex-grow-1 d-flex justify-content-center pt-4">
      <div
        class="container-lg bg-dark-mode rounded shadow p-4 w-100"
        style="max-width: 900px"
      >
        <router-view />
      </div>
    </div>
  </div>
</template>

<script setup></script>

<style scoped>
.bg-dark-mode {
  background-color: #1e1e1e; /* Binance-style dark gray */
  color: #e0e0e0;
}
</style>
