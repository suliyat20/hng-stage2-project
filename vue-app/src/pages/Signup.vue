<template>
<section class="auth">
<div class="auth-box">
<h2>Create Account</h2>
<p>Join the HNG Ticket System</p>

<form @submit.prevent="handleSignup">
<input
          type="text"
          v-model="name"
          placeholder="Full name"
          required
        />
<input
          type="email"
          v-model="email"
          placeholder="Email address"
          required
        />
<input
          type="password"
          v-model="password"
          placeholder="Create password"
          required
        />

<button type="submit" class="btn">Sign Up</button>
</form>

<p class="switch">
        Already have an account?
<router-link to="/login">Login</router-link>
</p>
</div>
</section>
</template>

<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";

const name = ref("");
const email = ref("");
const password = ref("");
const router = useRouter();

function handleSignup() {
  if (name.value && email.value && password.value) {
    alert("Signup successful ✅");
    router.push("/login");
  } else {
    alert("All fields are required ❌");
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

