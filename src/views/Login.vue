<template>
  <div class="flex items-center justify-center h-screen bg-gray-100">
    <div class="w-full max-w-md bg-white p-8 rounded shadow">
      <h2 class="text-2xl font-bold mb-6 text-center">Agent Login</h2>
      <form @submit.prevent="login">
        <input v-model="email" type="email" placeholder="Email"
          class="w-full mb-4 p-3 border rounded" />
        <input v-model="password" type="password" placeholder="Password"
          class="w-full mb-4 p-3 border rounded" />
        <button type="submit"
          class="w-full bg-blue-600 text-white py-3 rounded hover:bg-blue-700">
          Login
        </button>
      </form>
      <p class="mt-4 text-sm text-center">
        Don’t have an account?
        <router-link to="/register" class="text-blue-600">Register</router-link>
      </p>
      <p v-if="error" class="mt-4 text-red-600">{{ error }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";
import api from "../services/api";

const email = ref("");
const password = ref("");
const error = ref("");
const router = useRouter();

const login = async () => {
  try {
    const res = await api.post("/login", {
      email: email.value,
      password: password.value,
    });
    localStorage.setItem("token", res.data.token);
    router.push("/dashboard");
  } catch (err) {
    error.value = err.response?.data?.message || "Login failed";
  }
};
</script>
