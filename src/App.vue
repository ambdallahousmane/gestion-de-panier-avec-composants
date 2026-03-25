<script setup>
import { ref } from 'vue'
import ProductList from './components/ProductList.vue'
import Cart from './components/Cart.vue'
const cart = ref([])
const addToCart = (product) => {
  cart.value.push(product)
}
const removeFromCart = (index) => {
  cart.value.splice(index, 1)
}
</script>

<template>
  <h1>Panier</h1>
  <ProductList @add="addToCart" />
  <Cart :cart="cart" @remove="removeFromCart" />
</template>

