<template>
<section class="landing">
<div class="content">
<h1>Welcome to HNG Ticket App 🎟️</h1>
<p>
        Manage and track tickets easily with our modern and secure system.
        Login or Sign Up to continue.
</p>
<div class="buttons">
<router-link to="/login" class="btn">Login</router-link>
<router-link to="/signup" class="btn btn-outline">Sign Up</router-link>
</div>
</div>
</section>
</template>

<style scoped>
.landing {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 90vh;
  text-align: center;
  background: linear-gradient(135deg, #2ecc71, #27ae60);
  color: white;
  padding: 20px;
}

.content {
  max-width: 600px;
}

h1 {
  font-size: 2.5rem;
  margin-bottom: 10px;
}

p {
  font-size: 1.1rem;
  margin-bottom: 30px;
}

.buttons {
  display: flex;
  justify-content: center;
  gap: 15px;
}

.btn {
  background: white;
  color: #27ae60;
  padding: 10px 20px;
  text-decoration: none;
  border-radius: 8px;
  font-weight: 600;
  transition: all 0.3s ease;
}

.btn-outline {
  background: transparent;
  border: 2px solid white;
  color: white;
}

.btn:hover {
  background: #27ae60;
  color: white;
  border: 2px solid white;
}
</style>
