<template>
  <p>{{ product.name }} — {{ product.price }} руб.</p>
</template>

<script>
export default {
  props: ['product']
}
</script>