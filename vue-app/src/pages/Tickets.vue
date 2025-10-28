<template>
<div class="ticket-page">
<header class="topbar">
<h1>Ticket Management</h1>
<router-link to="/dashboard" class="btn back">← Back to Dashboard</router-link>
</header>

<form class="ticket-form" @submit.prevent="addTicket">
<input
        v-model="title"
        type="text"
        placeholder="Ticket Title"
        required
      />
<select v-model="status" required>
<option value="">Select status</option>
<option value="open">Open</option>
<option value="in_progress">In Progress</option>
<option value="closed">Closed</option>
</select>
<textarea
        v-model="description"
        placeholder="Ticket description"
></textarea>
<button class="btn">Add Ticket</button>
</form>

<section class="ticket-list">
<div
        v-for="(ticket, index) in tickets"
        :key="index"
        class="ticket-card"
        :class="ticket.status"
>
<h3>{{ ticket.title }}</h3>
<p>{{ ticket.description }}</p>
<span class="status">{{ ticket.status }}</span>

<div class="actions">
<button @click="editTicket(index)" class="edit">Edit</button>
<button @click="deleteTicket(index)" class="delete">Delete</button>
</div>
</div>
</section>
</div>
</template>

<script setup>
import { ref } from "vue";

const title = ref("");
const status = ref("");
const description = ref("");
const tickets = ref([]);

function addTicket() {
  if (!title.value || !status.value) {
    alert("Title and status are required ❌");
    return;
  }

  tickets.value.push({
    title: title.value,
    status: status.value,
    description: description.value,
  });

  title.value = "";
  status.value = "";
  description.value = "";

  alert("Ticket added successfully ✅");
}

function deleteTicket(index) {
  tickets.value.splice(index, 1);
  alert("Ticket deleted ✅");
}

function editTicket(index) {
  const t = tickets.value[index];
  title.value = t.title;
  status.value = t.status;
  description.value = t.description;
  deleteTicket(index);
}
</script>

<style scoped>
.ticket-page {
  max-width: 900px;
  margin: 50px auto;
  padding: 20px;
}

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
}

.ticket-form {
  display: flex;
  flex-direction: column;
  gap: 15px;
  background: #f9f9f9;
  padding: 25px;
  border-radius: 12px;
  box-shadow: 0 5px 10px rgba(0, 0, 0, 0.1);
}

input,
select,
textarea {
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
  cursor: pointer;
  font-weight: bold;
}

.btn.back {
  background: #3498db;
}

.btn:hover {
  background: #219150;
}

.ticket-list {
  margin-top: 40px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.ticket-card {
  background: white;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 5px 10px rgba(0, 0, 0, 0.1);
  position: relative;
}

.ticket-card h3 {
  margin: 0 0 5px;
}

.status {
  position: absolute;
  top: 10px;
  right: 20px;
  font-size: 12px;
  text-transform: uppercase;
  font-weight: bold;
}

.ticket-card.open .status {
  color: #27ae60;
}

.ticket-card.in_progress .status {
  color: #f39c12;
}

.ticket-card.closed .status {
  color: #95a5a6;
}

.actions {
  margin-top: 10px;
  display: flex;
  gap: 10px;
}

.edit {
  background: #f39c12;
  color: white;
  border: none;
  padding: 6px 10px;
  border-radius: 6px;
  cursor: pointer;
}

.delete {
  background: #e74c3c;
  color: white;
  border: none;
  padding: 6px 10px;
  border-radius: 6px;
  cursor: pointer;
}
</style>

