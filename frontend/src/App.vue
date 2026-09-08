<script setup lang="ts">
import headernav from "./components/header.vue";
</script>

<template>
  <headernav />
  <main>
    <RouterView />
  </main>
</template>

<style scoped>
main {
  height: fit-content;
  padding: 0;
  margin: 0;
  position: relative;
}
</style>
