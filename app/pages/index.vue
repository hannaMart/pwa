<script setup>
import { ref } from 'vue'

const showHello = ref(false)

const handleShow = () => {
  showHello.value = !showHello.value
}
</script>

<template>
  <h1>strona glowna</h1>

  <br />

  <button @click="handleShow">
    Pokaz / ukryj
  </button>

  <br />

  <!-- Tutaj jest v-if -->
  <p v-if="showHello">Widac mnie i jestem v-if</p>

  <br />

  <!-- Tutaj jest v-show -->
  <p v-show="showHello">Widac mnie i jestem v-show</p>
</template>

<style scoped>
h1{
    color:blueviolet;
}
</style>