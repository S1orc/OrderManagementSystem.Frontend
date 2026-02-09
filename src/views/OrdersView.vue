<template>
    <div class="orders">

        <!-- HEADER -->
        <div class="orders-header">
            <h3>Заказы</h3>
        </div>

        <!-- Фильтр -->
        <div class="toolbar">
            <label>Статус:</label>
            <select v-model="status" @change="load">
                <option value="">Все</option>
                <option value="New">Новый</option>
                <option value="InProgress">Выполняется</option>
                <option value="Completed">Выполнен</option>
            </select>
        </div>

        <!-- ORDERS -->
        <div v-for="o in pagedOrders"
             :key="o.id"
             class="order-card">
            <!-- HEADER -->
            <div class="order-header">
                <div>
                    <b>Заказ №{{ o.orderNumber }}</b>
                    <span class="status"
                          :class="statusClass(o.status)">
                        {{ statusText(o.status) }}
                    </span>
                </div>

                <div class="order-meta">
                    <div>Дата: {{ formatDate(o.orderDate) }}</div>
                    <div>Заказчик: {{ o.customer?.name }}</div>
                    <div>Сумма: {{ o.totalAmount }} ₽</div>
                </div>
            </div>

            <!-- ITEMS -->
            <table class="items-table">
                <thead>
                    <tr>
                        <th>Код</th>
                        <th>Товар</th>
                        <th>Кол-во</th>
                        <th>Цена</th>
                        <th>Сумма</th>
                    </tr>
                </thead>
                <tbody>
                    <tr v-for="i in o.items" :key="i.id">
                        <td>{{ i.productCode }}</td>
                        <td>{{ i.productName }}</td>
                        <td>{{ i.itemsCount }}</td>
                        <td>{{ i.itemPrice }}</td>
                        <td>{{ i.total }}</td>
                    </tr>
                </tbody>
            </table>


            <div class="actions">
                <!-- MANAGER -->
                <button v-if="isManager && o.status === 1"
                        @click="confirmOrder(o.id)">
                    Подтвердить
                </button>

                <button v-if="isManager && o.status === 2"
                        @click="completeOrder(o.id)">
                    Завершить
                </button>

                <!-- CUSTOMER -->
                <button v-if="isCustomer && o.status === 1"
                        class="danger"
                        @click="deleteOrder(o.id)">
                    Удалить
                </button>
            </div>
        </div>

        <!-- Пагинация -->
        <div class="pagination">
            <button :disabled="page === 1" @click="page--">←</button>
            Страница {{ page }} / {{ totalPages }}
            <button :disabled="page === totalPages" @click="page++">→</button>
        </div>

    </div>
</template>

<script setup>
    import { ref, computed, onMounted } from "vue";
    import api from "../services/api";

    const props = defineProps({
        role: {
            type: String,
            required: true
        }
    });

    /* Роли */
    const isCustomer = computed(() => props.role === "Customer");
    const isManager = computed(() => props.role === "Manager");

    const orders = ref([]);
    const status = ref("");
    const page = ref(1);
    const pageSize = 5;

    /* Пагинация */
    const totalPages = computed(() =>
        Math.ceil(orders.value.length / pageSize)
    );

    const pagedOrders = computed(() => {
        const start = (page.value - 1) * pageSize;
        return orders.value.slice(start, start + pageSize);
    });

    /* АПИ */
    async function load() {
        page.value = 1;

        orders.value = (
            await api.get("/orders", {
                params: status.value ? { status: status.value } : {}
            })
        ).data;
    }

    /* Действия */
    async function confirmOrder(id) {
        if (!confirm("Подтвердить заказ?")) return;

        await api.put(`/orders/${id}/status`, {
            status: 2,
            shipmentDate: new Date(Date.now() + 86400000)
        });

        load();
    }

    async function completeOrder(id) {
        if (!confirm("Завершить заказ?")) return;

        await api.put(`/orders/${id}/status`, {
            status: 3
        });

        load();
    }

    async function deleteOrder(id) {
        if (!confirm("Удалить заказ?")) return;

        await api.delete(`/orders/${id}`);
        load();
    }

    /* Хелперы */
    function statusText(s) {
        return {
            1: "Новый",
            2: "Выполняется",
            3: "Выполнен"
        }[s];
    }

    function statusClass(s) {
        return {
            1: "new",
            2: "progress",
            3: "done"
        }[s];
    }

    function formatDate(d) {
        return new Date(d).toLocaleString();
    }

    onMounted(load);
</script>

<style scoped>
    .orders {
        width: 100%;
    }

    .orders-header {
        margin-bottom: 10px;
    }

    .toolbar {
        margin-bottom: 15px;
    }

    .order-card {
        border: 1px solid #ddd;
        border-radius: 6px;
        padding: 12px;
        margin-bottom: 16px;
        background: #fafafa;
    }

    .order-header {
        display: flex;
        justify-content: space-between;
        margin-bottom: 10px;
    }

    .order-meta {
        font-size: 13px;
        color: #555;
    }

    .status {
        margin-left: 8px;
        padding: 2px 8px;
        border-radius: 4px;
        font-size: 12px;
    }

        .status.new {
            background: #e3f2fd;
        }

        .status.progress {
            background: #fff3cd;
        }

        .status.done {
            background: #e6f4ea;
        }

    .items-table {
        width: 100%;
        border-collapse: collapse;
    }

        .items-table th,
        .items-table td {
            border-bottom: 1px solid #ddd;
            padding: 6px;
            font-size: 13px;
        }

    .actions {
        margin-top: 10px;
    }

        .actions button {
            margin-right: 6px;
        }

    .pagination {
        margin: 15px 0;
    }

    .danger {
        background: #f8d7da;
    }
</style>
