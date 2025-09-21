<template>
  <div class="w-64 bg-gray-800 text-white p-4">
    <h2 class="text-xl font-bold mb-6">Chats</h2>
    <ul>
      <li v-for="chat in chats" :key="chat.id" @click="$emit('select', chat.id)"
          class="mb-2 cursor-pointer hover:text-yellow-300">
        {{ chat.user_name }} ({{ chat.status }})
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import api from "../services/api";

const chats = ref([]);
onMounted(async () => {
  const token = localStorage.getItem("token");
  const res = await api.get("/chats", { headers: { Authorization: `Bearer ${token}` }});
  chats.value = res.data;
});
</script>
