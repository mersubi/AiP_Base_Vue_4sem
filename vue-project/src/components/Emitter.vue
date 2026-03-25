<template>
  <button @click="sendEvent">Нажми меня</button>
</template>

<script>
export default {
  methods: {
    sendEvent() {
      this.$emit('my-event')
    }
  }
}
</script>