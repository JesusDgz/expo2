<script setup>
import { ref } from 'vue';
import FpDemo from './components/FpDemo.vue'
const nombre = ref('Pedrito')
</script>

<template>
  <div>
    <header class="header">
      <img alt="Vue logo" class="logo" src="./assets/logo.svg" width="80" />
      <h1>Programación Funcional en Vue</h1>
    </header>
  
    <main class="main">
      <FpDemo />
    </main>
  </div>
</template>

<style scoped>
.header {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 16px;
}

.logo {
  display: block;
}

.main {
  padding: 16px;
}
</style>
