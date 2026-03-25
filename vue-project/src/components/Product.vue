<template>
  <p>{{ name }} — {{ price }} руб.</p>
</template>

<script>
export default {
  props: ['name', 'price']
}
</script>