<template>
  <button @click="send">Отправить 100</button>
</template>

<script>
export default {
  methods: {
    send() {
      this.$emit('send', 100)
    }
  }
}
</script>