<template>
  <div class="products">

    <!-- HEADER -->
    <div class="products-header">
      <h3>Товары</h3>

      <button
        v-if="role === 'Manager'"
        class="primary"
        @click="openCreate = true"
      >
        + Добавить товар
      </button>
    </div>

    <!-- Таблица продуктов -->
    <table class="table">
      <thead>
        <tr>
          <th @click="sortBy('code')">Код {{ sortIcon('code') }}</th>
          <th @click="sortBy('name')">Название {{ sortIcon('name') }}</th>
          <th @click="sortBy('category')">Категория {{ sortIcon('category') }}</th>
          <th @click="sortBy('price')">Цена {{ sortIcon('price') }}</th>
          <th>Действия</th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="p in sortedProducts" :key="p.id">
          <td>{{ p.code }}</td>
          <td>{{ p.name }}</td>
          <td>{{ p.category }}</td>
          <td>{{ p.price }}</td>
          <td class="actions">

            <!-- Для менеджера -->
            <template v-if="role === 'Manager'">
              <button @click="openEditModal(p)">Редактировать</button>
              <button class="danger" @click="deleteProduct(p.id)">Удалить</button>
            </template>

            <!-- Кастомер -->
            <template v-if="role === 'Customer'">
              <input
                type="number"
                min="1"
                v-model.number="cartCounts[p.id]"
                class="qty"
              />
              <button @click="addToCart(p)">В корзину</button>
            </template>

          </td>
        </tr>
      </tbody>
    </table>

    <!-- Корзина -->
    <div v-if="role === 'Customer' && cart.length" class="cart">
      <h4>Корзина</h4>

      <ul>
        <li v-for="c in cart" :key="c.productId">
          {{ c.name }} × {{ c.itemsCount }}
        </li>
      </ul>

      <button class="primary" @click="submitOrder">
        Оформить заказ
      </button>
    </div>

    <!-- Модалка создания -->
    <Transition name="fade">
      <div v-if="openCreate" class="modal-backdrop">
        <div class="modal">
          <h4>Добавление товара</h4>

          <div class="form">
            <div class="form-field">
              <label>Код</label>
              <input v-model="newProduct.code" />
            </div>

            <div class="form-field">
              <label>Название</label>
              <input v-model="newProduct.name" />
            </div>

            <div class="form-field">
              <label>Категория</label>
              <input v-model="newProduct.category" />
            </div>

            <div class="form-field">
              <label>Цена</label>
              <input type="number" v-model.number="newProduct.price" />
            </div>
          </div>

          <div class="modal-footer">
            <button @click="closeCreate">Отмена</button>
            <button class="primary" @click="createProduct">
              Сохранить
            </button>
          </div>
        </div>
      </div>
    </Transition>

    <!-- Модалка редактирования -->
    <Transition name="fade">
      <div v-if="openEdit" class="modal-backdrop">
        <div class="modal">
          <h4>Редактирование товара</h4>

          <div class="form">
            <div class="form-field">
              <label>Код</label>
              <input v-model="editProduct.code" />
            </div>

            <div class="form-field">
              <label>Название</label>
              <input v-model="editProduct.name" />
            </div>

            <div class="form-field">
              <label>Категория</label>
              <input v-model="editProduct.category" />
            </div>

            <div class="form-field">
              <label>Цена</label>
              <input type="number" v-model.number="editProduct.price" />
            </div>
          </div>

          <div class="modal-footer">
            <button @click="closeEdit">Отмена</button>
            <button class="primary" @click="saveEdit">
              Сохранить
            </button>
          </div>
        </div>
      </div>
    </Transition>

  </div>
</template>

<script setup>
import { ref, computed, onMounted } from "vue";
import api from "../services/api";

defineProps({
  role: {
    type: String,
    required: true
  }
});

const products = ref([]);
const openCreate = ref(false);
const openEdit = ref(false);

const newProduct = ref({
  code: "",
  name: "",
  category: "",
  price: 0
});

const editProduct = ref({});

/* ===== Сортировки ===== */
const sortKey = ref("");
const sortDir = ref("asc");

function sortBy(key) {
  if (sortKey.value === key) {
    sortDir.value = sortDir.value === "asc" ? "desc" : "asc";
  } else {
    sortKey.value = key;
    sortDir.value = "asc";
  }
}

function sortIcon(key) {
  if (sortKey.value !== key) return "";
  return sortDir.value === "asc" ? "▲" : "▼";
}

const sortedProducts = computed(() => {
  if (!sortKey.value) return products.value;

  return [...products.value].sort((a, b) => {
    let aVal = a[sortKey.value];
    let bVal = b[sortKey.value];

    if (typeof aVal === "string") {
      aVal = aVal.toLowerCase();
      bVal = bVal.toLowerCase();
    }

    return sortDir.value === "asc"
      ? aVal > bVal ? 1 : -1
      : aVal < bVal ? 1 : -1;
  });
});

/ Корзинка /
const cart = ref([]);
const cartCounts = ref({});

/ АПИШКА /
async function load() {
  products.value = (await api.get("/products")).data;
}

async function createProduct() {
  await api.post("/products", newProduct.value);
  closeCreate();
  load();
}

function openEditModal(p) {
  editProduct.value = { ...p }; // <-- ВАЖНО
  openEdit.value = true;
}

async function saveEdit() {
  await api.put(`/products/${editProduct.value.id}`, editProduct.value);
  closeEdit();
  load();
}

async function deleteProduct(id) {
  if (!confirm("Удалить товар?")) return;
  await api.delete(`/products/${id}`);
  load();
}

/ Действия /
function addToCart(p) {
  const count = cartCounts.value[p.id] || 1;

  const existing = cart.value.find(x => x.productId === p.id);
  if (existing) {
    existing.itemsCount += count;
  } else {
    cart.value.push({
      productId: p.id,
      name: p.name,
      itemsCount: count
    });
  }

  cartCounts.value[p.id] = 1;
}

async function submitOrder() {
  await api.post("/orders", {
    items: cart.value.map(x => ({
      productId: x.productId,
      itemsCount: x.itemsCount
    }))
  });

  cart.value = [];
  alert("Заказ оформлен");
}

/ Хелперы /
function closeCreate() {
  openCreate.value = false;
  newProduct.value = { code: "", name: "", category: "", price: 0 };
}

function closeEdit() {
  openEdit.value = false;
  editProduct.value = {};
}

onMounted(load);
</script>

<style scoped>
.products {
  width: 100%;
}

.products-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 12px;
}

.table {
  width: 100%;
  border-collapse: collapse;
}

.table th,
.table td {
  padding: 8px;
  border-bottom: 1px solid #ddd;
  font-size: 14px;
}

.table th {
  cursor: pointer;
}

.actions button {
  margin-right: 6px;
}

.qty {
  width: 60px;
}

.cart {
  margin-top: 20px;
}

.primary {
  background: #e3f2fd;
}

.danger {
  background: #f8d7da;
}

.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.3);
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal {
  background: #fff;
  padding: 20px;
  border-radius: 10px;
  width: 420px;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.form-field {
  display: flex;
  flex-direction: column;
}

.form-field label {
  font-size: 13px;
  color: #555;
}

.form-field input {
  padding: 6px 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

.modal-footer {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 15px;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>