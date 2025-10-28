<template>
<section class="auth">
<div class="auth-box">
<h2>Login</h2>
<p>Access your HNG Ticket account</p>

<form @submit.prevent="handleLogin">
<input
          type="email"
          v-model="email"
          placeholder="Enter your email"
          required
        />
<input
          type="password"
          v-model="password"
          placeholder="Enter your password"
          required
        />

<button type="submit" class="btn">Login</button>
</form>

<p class="switch">
        Don’t have an account?
<router-link to="/signup">Sign Up</router-link>
</p>
</div>
</section>
</template>

<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";

const email = ref("");
const password = ref("");
const router = useRouter();

function handleLogin() {
  if (email.value && password.value) {
    alert("Login successful ✅");
    router.push("/dashboard");
  } else {
    alert("Please fill in both fields ❌");
  }
}
</script>

<style scoped>
.auth {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 90vh;
  background: linear-gradient(135deg, #27ae60, #2ecc71);
  color: #fff;
}

.auth-box {
  background: white;
  color: #333;
  padding: 40px;
  border-radius: 12px;
  width: 350px;
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.15);
  text-align: center;
}

h2 {
  margin-bottom: 10px;
  color: #27ae60;
}

form {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

input {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 8px;
}

.btn {
  background: #27ae60;
  color: white;
  border: none;
  padding: 10px;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
}

.btn:hover {
  background: #219150;
}

.switch {
  margin-top: 10px;
}

.switch a {
  color: #27ae60;
  font-weight: bold;
}
</style>
