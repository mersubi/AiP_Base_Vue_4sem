<template>
  <p :style="{ color: color }">{{ text }}</p>
</template>

<script>
export default {
  props: ['text', 'color']
}
</script>