<template>
  <div class="h-screen flex items-center justify-center bg-gray-50">
    <div class="bg-white p-8 rounded shadow text-center">
      <h1 class="text-2xl font-bold mb-4">Welcome, {{ user?.name }}</h1>
      <p class="text-gray-600 mb-6">You are logged in as {{ user?.email }}</p>
      <button @click="logout"
        class="px-6 py-3 bg-red-600 text-white rounded hover:bg-red-700">
        Logout
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import { useRouter } from "vue-router";
import api from "../services/api";

const user = ref(null);
const router = useRouter();

onMounted(async () => {
  try {
    const res = await api.get("/user");
    user.value = res.data;
  } catch {
    router.push("/login");
  }
});

const logout = () => {
  localStorage.removeItem("token");
  router.push("/login");
};
</script>
