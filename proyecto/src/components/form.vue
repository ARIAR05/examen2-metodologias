<template>
  <div class="form-container">
    <h2>Formulario de Registro</h2>
    <form @submit.prevent="handleSubmit">
      <!-- Nombre -->
      <div class="field">
        <label for="nombre">Nombre</label>
        <input v-model="nombre" type="text" id="nombre" />
        <span v-if="errors.nombre">{{ errors.nombre }}</span>
      </div>

      <!-- Dirección -->
      <div class="field">
        <label for="direccion">Dirección</label>
        <input v-model="direccion" type="text" id="direccion" />
        <span v-if="errors.direccion">{{ errors.direccion }}</span>
      </div>

      <!-- Edad -->
      <div class="field">
        <label for="edad">Edad</label>
        <input v-model="edad" type="number" id="edad" />
        <span v-if="errors.edad">{{ errors.edad }}</span>
      </div>

      <button type="submit">Registrar</button>
    </form>

    <!-- Resultado -->
    <div v-if="submitted">
      <h3>Datos enviados:</h3>
      <p><b>Nombre:</b> {{ nombre }}</p>
      <p><b>Dirección:</b> {{ direccion }}</p>
      <p><b>Edad:</b> {{ edad }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const nombre = ref("");
const direccion = ref("");
const edad = ref("");

const errors = ref({});
const submitted = ref(false);

function validate() {
  errors.value = {};

  // Validación abstracta
  if (!nombre.value || !/^[a-zA-Z\s]+$/.test(nombre.value)) {
    errors.value.nombre =
      "El nombre no puede estar vacío y solo debe contener letras.";
  }
  if (!direccion.value || direccion.value.length < 5) {
    errors.value.direccion =
      "La dirección es obligatoria y debe tener al menos 5 caracteres.";
  }
  if (!edad.value || edad.value < 18 || edad.value > 100) {
    errors.value.edad = "La edad debe ser un número entre 18 y 100.";
  }

  return Object.keys(errors.value).length === 0;
}

function handleSubmit() {
  submitted.value = false;
  if (validate()) {
    submitted.value = true;
  }
}
</script>

<style scoped>
.form-container {
  max-width: 400px;
  margin: auto;
  padding: 1rem;
  border: 1px solid #ddd;
  border-radius: 8px;
}
.field {
  margin-bottom: 1rem;
}
label {
  display: block;
  font-weight: bold;
}
input {
  width: 100%;
  padding: 0.4rem;
  margin-top: 0.2rem;
}
span {
  color: red;
  font-size: 0.9rem;
}
button {
  background: #42b883;
  color: white;
  padding: 0.6rem 1rem;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
button:hover {
  background: #339970;
}
</style>
