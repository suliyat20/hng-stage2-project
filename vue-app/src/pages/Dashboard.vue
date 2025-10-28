<template>
<div class="dashboard">
<header class="topbar">
<h1>HNG Ticket Dashboard</h1>
<button @click="logout" class="logout-btn">Logout</button>
</header>

<section class="stats">
<div class="card open">
<h3>Open Tickets</h3>
<p>{{ openCount }}</p>
</div>
<div class="card progress">
<h3>In Progress</h3>
<p>{{ inProgressCount }}</p>
</div>
<div class="card closed">
<h3>Closed Tickets</h3>
<p>{{ closedCount }}</p>
</div>
</section>

<section class="actions">
<router-link to="/tickets" class="btn">
        Go to Ticket Management
</router-link>
</section>
</div>
</template>

<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";

const openCount = ref(4);
const inProgressCount = ref(2);
const closedCount = ref(5);

const router = useRouter();

function logout() {
  alert("Logged out successfully ✅");
  router.push("/login");
}
</script>

<style scoped>
.dashboard {
  max-width: 1200px;
  margin: 50px auto;
  padding: 20px;
}

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 40px;
}

.logout-btn {
  background: #e74c3c;
  color: white;
  padding: 8px 16px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}

.logout-btn:hover {
  background: #c0392b;
}

.stats {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 20px;
}

.card {
  flex: 1;
  min-width: 250px;
  padding: 30px;
  border-radius: 12px;
  color: white;
  text-align: center;
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.15);
}

.open {
  background: #27ae60;
}

.progress {
  background: #f39c12;
}

.closed {
  background: #95a5a6;
}

.actions {
  text-align: center;
  margin-top: 40px;
}

.btn {
  background: #27ae60;
  color: white;
  text-decoration: none;
  padding: 12px 20px;
  border-radius: 8px;
  font-weight: bold;
}

.btn:hover {
  background: #219150;
}
</style>

