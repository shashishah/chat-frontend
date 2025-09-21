<template>
  <div class="flex items-center justify-center h-screen bg-gray-100">
    <div class="w-full max-w-md bg-white p-8 rounded shadow">
      <h2 class="text-2xl font-bold mb-6 text-center">Register Agent</h2>
      <form @submit.prevent="register">
        <input v-model="name" type="text" placeholder="Name"
          class="w-full mb-4 p-3 border rounded" />
        <input v-model="email" type="email" placeholder="Email"
          class="w-full mb-4 p-3 border rounded" />
        <input v-model="password" type="password" placeholder="Password"
          class="w-full mb-4 p-3 border rounded" />
        <button type="submit"
          class="w-full bg-blue-600 text-white py-3 rounded hover:bg-blue-700">
          Register
        </button>
      </form>
      <p class="mt-4 text-sm text-center">
        Already have an account?
        <router-link to="/login" class="text-blue-600">Login</router-link>
      </p>
      <p v-if="error" class="mt-4 text-red-600">{{ error }}</p>
      <p v-if="success" class="mt-4 text-green-600">{{ success }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import api from "../services/api";

const name = ref("");
const email = ref("");
const password = ref("");
const error = ref("");
const success = ref("");

const register = async () => {
  try {
    const res = await api.post("/register", {
      name: name.value,
      email: email.value,
      password: password.value,
    });
    success.value = res.data.message;
    error.value = "";
  } catch (err) {
    error.value = err.response?.data?.message || "Registration failed";
  }
};
</script>
