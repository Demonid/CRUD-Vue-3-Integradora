<template>
  <div class="table-responsive">
    <table
      class="table table-dark table-striped table-bordered border-secondary"
    >
      <thead class="table-dark">
        <tr>
          <th>Nombre</th>
          <th>Email</th>
          <th>Acciones</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="user in users" :key="user.id">
          <td>{{ user.name }}</td>
          <td>{{ user.email }}</td>
          <td>
            <button
              class="btn btn-outline-warning btn-sm me-2"
              @click="edit(user)"
            >
              Editar
            </button>
            <button
              class="btn btn-outline-danger btn-sm"
              @click="remove(user.id)"
            >
              Eliminar
            </button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>

  <!-- Modal -->
  <div
    class="modal fade"
    id="editModal"
    tabindex="-1"
    aria-hidden="true"
    ref="modalRef"
  >
    <div class="modal-dialog">
      <div class="modal-content bg-dark text-light border-secondary">
        <form @submit.prevent="updateUser">
          <div class="modal-header border-secondary">
            <h5 class="modal-title">Editar Usuario</h5>
            <button
              type="button"
              class="btn-close btn-close-white"
              data-bs-dismiss="modal"
            ></button>
          </div>
          <div class="modal-body">
            <div class="mb-3">
              <label>Nombre</label>
              <input
                v-model="edited.name"
                type="text"
                class="form-control bg-dark text-light border-secondary"
                required
              />
            </div>
            <div class="mb-3">
              <label>Email</label>
              <input
                v-model="edited.email"
                type="email"
                class="form-control bg-dark text-light border-secondary"
                required
              />
            </div>
          </div>
          <div class="modal-footer border-secondary">
            <button class="btn btn-secondary" data-bs-dismiss="modal">
              Cancelar
            </button>
            <button class="btn btn-primary" type="submit">
              Guardar Cambios
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import { Modal } from "bootstrap";

const props = defineProps(["users"]);
const emit = defineEmits(["user-updated"]);

const edited = ref({ id: null, name: "", email: "" });
const modalRef = ref(null);
let modalInstance = null;

const edit = (user) => {
  edited.value = { ...user };
  if (!modalInstance) {
    modalInstance = new Modal(modalRef.value);
  }
  modalInstance.show();
};

const updateUser = () => {
  const stored = JSON.parse(localStorage.getItem("users")) || [];
  const index = stored.findIndex((u) => u.id === edited.value.id);
  if (index !== -1) {
    stored[index] = { ...edited.value };
    localStorage.setItem("users", JSON.stringify(stored));
    emit("user-updated");
    modalInstance.hide();
  }
};

const remove = (id) => {
  const stored = JSON.parse(localStorage.getItem("users")) || [];
  const filtered = stored.filter((u) => u.id !== id);
  localStorage.setItem("users", JSON.stringify(filtered));
  emit("user-updated");
};
</script>
