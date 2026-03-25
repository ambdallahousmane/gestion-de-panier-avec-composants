<script setup>
import {computed} from 'vue'
const props = defineProps(['cart'])
const emit = defineEmits(['remove'])
const total = computed(() => {
  return props.cart.reduce((sum, item) => {
    return sum + item.price
  }, 0)
})
</script>

<template>
  <h2>Panier</h2>
  <div v-for="(item, index) in props.cart" :key="index">
    {{ item.name }} - {{ item.price }}€
    <button @click="emit('remove', index)">Supprimer</button>
  </div>
  <h3>Total : {{ total }}€</h3>
</template>
