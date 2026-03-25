<script setup>
const product = defineProps(['product'])
const emit = defineEmits(['add'])
</script>

<template>
  <div>
    {{ product.name }} - {{ product.price }}€
    <button @click="emit('add')">Ajouter</button>
  </div>
</template>
