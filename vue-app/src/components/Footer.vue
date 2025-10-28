<template>
<footer class="footer">
<p>© {{ year }} HNG Ticket App | Built with ❤️ using Vue.js</p>
</footer>
</template>

<script setup>
const year = new Date().getFullYear()
</script>

<style scoped>
.footer {
  text-align: center;
  background: #2c3e50;
  color: white;
  padding: 10px 0;
  position: fixed;
  width: 100%;
  bottom: 0;
  font-size: 14px;
}
</style>
