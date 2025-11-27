<script setup>
import NavBar from "./components/NavBar.vue";
</script>

<template>
  <NavBar />
  <router-view />
</template>

<style scoped>
.navbar {
  background-color: rgb(57, 125, 170) !important;
}
.nav-link {
  color: rgb(0, 0, 0) !important;
  font-weight: 500;
}
.nav-link:hover {
  text-decoration: underline;
}
</style>
