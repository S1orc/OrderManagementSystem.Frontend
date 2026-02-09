<template>
  <div class="app">
    <!-- ===== HEADER ===== -->
    <header class="header">
      <div>
        <strong>
          Пользователь: {{ userName }} ({{ role }})
        </strong>
      </div>

      <div class="nav">
        <button
          :class="{ active: tab === 'orders' }"
          @click="tab = 'orders'"
        >
          Заказы
        </button>

        <button
          :class="{ active: tab === 'products' }"
          @click="tab = 'products'"
        >
          Товары
        </button>
      </div>

      <button @click="logout">
        Выйти
      </button>
    </header>

    <main class="main">
      <OrdersView v-if="tab === 'orders'" :role="role" />
      <ProductsView v-if="tab === 'products'" :role="role" />
    </main>

    <!-- ===== FOOTER ===== -->
    <footer class="footer">
      Статус: система работает · {{ systemMessage }}
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import { useRouter } from "vue-router";
import api from "../services/api";

import OrdersView from "./OrdersView.vue";
import ProductsView from "./ProductsView.vue";

const router = useRouter();
const tab = ref("orders");

const userName = ref("");
const role = ref("");
const systemMessage = ref("Готово");

const roleMap = {
  1: "Customer",
  2: "Manager"
};

async function loadUser() {
  const res = await api.get("/auth/me");
  userName.value = res.data.userName;
  role.value = roleMap[res.data.role];
}

function logout() {
  localStorage.clear();
  router.push("/login");
}

onMounted(loadUser);
</script>
