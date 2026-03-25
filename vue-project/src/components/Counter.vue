<template>
  <p>Счётчик: {{ count }}</p>
</template>

<script>
export default {
  props: {
    start: Number
  },
  data() {
    return {
      count: this.start
    }
  }
}
</script>