<template>
  <div class="flex-1 p-6 bg-gray-100 flex flex-col">
    <div class="flex-1 overflow-y-auto mb-2">
      <div v-for="msg in messages" :key="msg.id" class="mb-2">
        <span :class="msg.sender_type==='agent'?'text-blue-600':'text-green-600'">
          {{ msg.sender_type }}:
        </span>
        {{ msg.message }}
      </div>
    </div>
    <div class="flex">
      <input v-model="newMessage" placeholder="Type a message" class="flex-1 p-2 border rounded"/>
      <button @click="sendMessage" class="ml-2 p-2 bg-blue-600 text-white rounded">Send</button>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from "vue";
import api from "../services/api";

const props = defineProps({ chatId: Number });
const messages = ref([]);
const newMessage = ref("");

const fetchMessages = async () => {
  if (!props.chatId) return;
  const token = localStorage.getItem("token");
  const res = await api.get(`/chats/${props.chatId}/messages`, { headers: { Authorization: `Bearer ${token}` }});
  messages.value = res.data;
};

watch(() => props.chatId, fetchMessages);

const sendMessage = async () => {
  if (!newMessage.value) return;
  const token = localStorage.getItem("token");
  await api.post(`/chats/${props.chatId}/send`, { message: newMessage.value }, { headers: { Authorization: `Bearer ${token}` }});
  newMessage.value = "";
  fetchMessages();
};
</script>
