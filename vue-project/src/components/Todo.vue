<template>
  <li>
    {{ text }}
    <button @click="remove">Удалить</button>
  </li>
</template>

<script>
export default {
  props: ['text'],
  methods: {
    remove() {
      this.$emit('remove')
    }
  }
}
</script>