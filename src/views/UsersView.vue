<template>
  <div>
    <h3>Пользователи</h3>

    <ul>
      <li v-for="u in users" :key="u.id">
        {{ u.email }} — {{ u.role }}
        <button @click="remove(u.id)">Удалить</button>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import api from "../services/api";

const users = ref([]);

async function load() {
  users.value = (await api.get("/users")).data;
}

async function remove(id) {
  await api.delete(`/users/${id}`);
  load();
}

onMounted(load);
</script>
