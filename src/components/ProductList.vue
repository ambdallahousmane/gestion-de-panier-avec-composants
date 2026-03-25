<script setup>
  import ProductItem from './ProductItem.vue'
  const emit = defineEmits(['add'])
  const products = [
    {id: 1, name: 'chausette', price: 10 },
    {id: 2, name: 'parfum', price: 20 }
  ]
</script>

<template>
  <h2>Produits</h2>
  <ProductItem
  v-for="product in products"
  :key="product.id"
  :product="product"
  @add="emit('add', product)" />
</template>
