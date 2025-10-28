<template>
<nav class="navbar">
<h1 class="logo">HNG Ticket App</h1>
<ul class="nav-links">
<li><router-link to="/">Home</router-link></li>
<li><router-link to="/dashboard">Dashboard</router-link></li>
<li><router-link to="/tickets">Tickets</router-link></li>
<li v-if="loggedIn">
<button @click="logout" class="logout-btn">Logout</button>
</li>
</ul>
</nav>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const loggedIn = ref(localStorage.getItem('user'))

function logout() {
  localStorage.removeItem('user')
  loggedIn.value = null
  router.push('/')
}
</script>

<style scoped>
.navbar {
  background: #2ecc71;
  color: white;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 40px;
}

.logo {
  font-size: 20px;
  font-weight: bold;
}

.nav-links {
  list-style: none;
  display: flex;
  gap: 20px;
  margin: 0;
  padding: 0;
}

.nav-links a {
  color: white;
  text-decoration: none;
  font-weight: 500;
}

.nav-links a:hover {
  text-decoration: underline;
}

.logout-btn {
  background: #e74c3c;
  border: none;
  color: white;
  padding: 6px 12px;
  border-radius: 6px;
  cursor: pointer;
}

.logout-btn:hover {
  background: #c0392b;
}
</style>

