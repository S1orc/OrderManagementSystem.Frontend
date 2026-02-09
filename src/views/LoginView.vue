<template>
    <div class="login-page">
        <div class="login-card">
            <h2>Order Management System</h2>

            <div class="field">
                <label>Email</label>
                <input v-model="email"
                       type="email"
                       placeholder="Введите email" />
            </div>

            <div class="field">
                <label>Пароль</label>
                <input v-model="password"
                       type="password"
                       placeholder="Введите пароль" />
            </div>

            <div v-if="error" class="error">
                {{ error }}
            </div>

            <button @click="login">
                Войти
            </button>
        </div>
    </div>
</template>

<script setup>
    import { ref } from "vue";
    import { useRouter } from "vue-router";
    import api from "../services/api";

    const router = useRouter();

    const email = ref("");
    const password = ref("");
    const error = ref("");

    async function login() {
        error.value = "";

        try {
            const res = await api.post("/auth/login", {
                email: email.value,
                password: password.value
            });

            localStorage.setItem("token", res.data.token);
            localStorage.setItem("role", res.data.role);
            localStorage.setItem("customerId", res.data.customerId ?? "");

            router.push("/");
        } catch {
            error.value = "Неверный email или пароль";
        }
    }
</script>

<style scoped>
    .login-page {
        height: 100vh;
        display: flex;
        align-items: center;
        justify-content: center;
        background: #f4f6f8;
    }

    .login-card {
        width: 340px;
        padding: 25px;
        background: #ffffff;
        border-radius: 8px;
        border: 1px solid #ddd;
        box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
    }

        .login-card h2 {
            text-align: center;
            margin-bottom: 20px;
            font-weight: 500;
        }

    .field {
        margin-bottom: 15px;
    }

        .field label {
            display: block;
            font-size: 13px;
            margin-bottom: 4px;
            color: #555;
        }

        .field input {
            width: 100%;
            padding: 8px;
            border: 1px solid #ccc;
            border-radius: 4px;
            font-size: 14px;
        }

            .field input:focus {
                outline: none;
                border-color: #999;
            }

    button {
        width: 100%;
        padding: 9px;
        border: none;
        border-radius: 4px;
        background: #e0e0e0;
        cursor: pointer;
        font-size: 14px;
    }

        button:hover {
            background: #d6d6d6;
        }

    .error {
        margin-bottom: 10px;
        font-size: 13px;
        color: #b00020;
        text-align: center;
    }
</style>
