<template>
  <div class="flex items-center justify-center h-screen">
    <div class="bg-white p-8 rounded shadow w-96">
      <h2 class="text-xl font-bold mb-4">Agent Login</h2>
      <input v-model="email" placeholder="Email" class="w-full mb-2 p-2 border rounded"/>
      <input type="password" v-model="password" placeholder="Password" class="w-full mb-4 p-2 border rounded"/>
      <button @click="login" class="w-full bg-blue-600 text-white p-2 rounded">Login</button>
      <p v-if="error" class="text-red-500 mt-2">{{ error }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import api from "../services/api";

const email = ref("");
const password = ref("");
const error = ref("");

const login = async () => {
  try {
    const res = await api.post("/login", { email: email.value, password: password.value });
    localStorage.setItem("token", res.data.token);
    window.location.reload(); // reload dashboard
  } catch (err) {
    error.value = err.response.data.message;
  }
};
</script>
