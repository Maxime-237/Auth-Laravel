<template>
    <div class="auth-container">
        <h2>Login</h2>

        <input type="email" placeholder="Email" v-model="email" />
        <input type="password" placeholder="Password" v-model="password" />

        <button @click="handleLogin" :disabled="loading">
            {{ loading ? "Logging in..." : "Login" }}
        </button>
        <p v-if="message" class="message">{{ message }}</p>
        <p>
            Don't have an account?
            <router-link to="/register">Register here</router-link>
        </p>
    </div>
</template>

<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";
import { useAuthStore } from "@/stores/auth";
import { apiRequest } from "@/services/api";

const router = useRouter();
const auth = useAuthStore();


const email = ref("");
const password = ref("");
const loading = ref(false);
const message = ref("");


async function handleLogin () {
    loading.value = true;
    message.value = "";

    try {
        const user = await apiRequest("/api/login", {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'Accept': 'application/json'
            },

            Credentials: 'include',
            body: JSON.stringify({
                email: email.value,
                password: password.value
            }),

        });
        auth.setUser(user);
        router.push("/");
    } catch (error) {
        message.value = error.message || "Login failed. Please try again.";
    } finally {
        loading.value = false;
    }
};

</script>

<style scoped>
.auth-container {
    max-width: 400px;
    margin: 2rem auto;
    display: flex;
    flex-direction: column;
    gap: 1rem;
    padding: 2rem;
    border: 1px solid #ccc;
    border-radius: 8px;
    background-color: #007bff;
    color: white;
}
h2 {
    text-align: center;
    margin-bottom: 1rem;
}
input {
    padding: 0.5rem;
    font-size: 1rem;
    border: 1px solid #ccc;
    border-radius: 4px;
}
input:focus {
    outline: none;
    border-color: #007bff;
    box-shadow: 0 0 5px rgba(0, 123, 255, 0.5);
}
button {
    padding: 0.6rem;
    font-size: 1rem;
    border: none;
    border-radius: 4px;
    background-color: #007bff;
    color: white;
    cursor: pointer;
}
button:disabled {
    background-color: #6c757d;
    cursor: not-allowed;
}
.message {
    color: red;
    font-size: 0.9rem;
}
</style>
