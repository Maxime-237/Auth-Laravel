<template>
    <div class="auth-container">
        <h2>Register</h2>
        <input type="text" placeholder="Name" v-model="name" />
        <input type="email" placeholder="Email" v-model="email" />
        <input type="password" placeholder="Password" v-model="password" />
        <input type="password" Placeholder="Confirm Password" v-model="passwordConfirm" />
        <button @click="handleRegister" :disabled="loading">
            {{ loading ? "Registering..." : "Register" }}
        </button>
        <p v-if="message" class="message">{{ message }}</p>
        <p>
            Already have an account?
            <router-link to="/login">Login here</router-link>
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

const name = ref("");
const email = ref("");
const password = ref("");
const passwordConfirm = ref("");
const loading = ref(false);
const message = ref("");

async function handleRegister() {

    message.value = "";

    if (password.value !== passwordConfirm.value) {
        message.value = "Passwords do not match.";
        loading.value = false;
        return;
    }

    loading.value = true;

    try {
        await apiRequest("/api/register", {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'Accept': 'application/json'
            },
            Credentials: 'include',
            body: JSON.stringify({
                name: name.value,
                email: email.value,
                password: password.value,
                password_confirmation: passwordConfirm.value,
            })
        });

        //Redirect to login page automatically after successful registration
        // auth.setUser(user);
        router.push("/login");
    } catch (error) {
        message.value = error.message || "Registration failed. Please try again.";
    } finally {
        loading.value = false;
    }
}
</script>

<style scoped>
.auth-container {
    max-width: 400px;
    margin: 2rem auto;
    padding: 1.8rem;
    border: 1px solid #ccc;
    border-radius: 5px;
    background-color: #f9f9f9;
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
    gap: 1rem;
}
.auth-container h2 {
    text-align: center;
    margin-bottom: 20px;
}
.auth-container input {
    width: 100%;
    padding: 10px;
    margin-bottom: 10px;
    border: 1px solid #ccc;
    border-radius: 3px;
}
input:focus {
    border-color: #007bff;
    outline: none;
}
.auth-container button {
    width: 100%;
    padding: 10px;
    background-color: #007bff;
    color: white;
    border: none;
    border-radius: 3px;
    cursor: pointer;
}
.auth-container button:disabled {
    background-color: #6c757d;
    cursor: not-allowed;
}
.auth-container .message {
    color: red;
    text-align: center;
    margin-top: 10px;
}
.auth-container p {
    text-align: center;
    margin-top: 15px;
}
.auth-container p a {
    color: #007bff;
    text-decoration: none;
}
.auth-container p a:hover {
    text-decoration: underline;
}
</style>
