<template>
  <router-view />
</template>

<script setup>
import { ref, reactive, watch } from "vue";
import api from "./services/api";

const chats = ref([]);
const selectedChat = ref(null);
const activeChat = reactive({ user_name: "" });
const messages = ref([]);
const newMessage = ref("");

// Fetch chats from Laravel API
const fetchChats = async () => {
  const token = localStorage.getItem("token");
  const res = await api.get("/chats", { headers: { Authorization: `Bearer ${token}` } });
  chats.value = res.data;
};

// Fetch messages for selected chat
const fetchMessages = async () => {
  if (!selectedChat.value) return;
  const token = localStorage.getItem("token");
  const res = await api.get(`/chats/${selectedChat.value}/messages`, {
    headers: { Authorization: `Bearer ${token}` },
  });
  messages.value = res.data;

  // Update activeChat name
  const chat = chats.value.find((c) => c.id === selectedChat.value);
  if (chat) activeChat.user_name = chat.user_name;
};

// Send message
const sendMessage = async () => {
  if (!newMessage.value || !selectedChat.value) return;
  const token = localStorage.getItem("token");
  await api.post(
    `/chats/${selectedChat.value}/send`,
    { message: newMessage.value },
    { headers: { Authorization: `Bearer ${token}` } }
  );
  newMessage.value = "";
  fetchMessages();
};

// Handle chat selection
const selectChat = (chatId) => {
  selectedChat.value = chatId;
  fetchMessages();
};

// Initial fetch
fetchChats();

// Optional: poll every 5s for new messages
setInterval(() => {
  if (selectedChat.value) fetchMessages();
}, 5000);
</script>

<style>
.sidebar-flush > * {
  margin-left: 0 !important;
  padding-left: 0 !important;
}
</style>
