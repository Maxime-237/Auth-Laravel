<template>
    <div class="dashbord-container">
        <h2>Welcome, {{ auth.user?.name || 'User' }}</h2>
        <p>Email: {{ auth.user?.email }}</p>
         <button @click="handleLogout()" :disabled="loading">
            {{ loading ? "Logging out..." : "Logout" }}
        </button>
    </div>
</template>

<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";
import { useAuthStore } from "@/stores/auth";

const router = useRouter();
const auth = useAuthStore();

const loading = ref(false);

async function handleLogout() {
    loading.value = true;
    try {
        await auth.logout();
        router.push("/login");
    } catch (error) {
        alert("Logout failed:", error);
    } finally {
        loading.value = false;
    }
}
</script>

<style scoped>
.dashbord-container {
    max-width: 400px;
    margin: 2rem auto;
    padding: 20px;
    border: 1px solid #ccc;
    border-radius: 5px;
    text-align: center;
}
button {
    margin-top: 20px;
    padding: 10px 20px;
    background-color: #007bff;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}
button:disabled {
    background-color: #6c757d;
    cursor: not-allowed;
}
</style>
