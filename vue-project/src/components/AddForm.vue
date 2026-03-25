<template>
  <div>
    <input v-model="newItem" placeholder="Введите текст" />
    <button @click="add">Добавить</button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      newItem: ''
    }
  },
  methods: {
    add() {
      if (this.newItem.trim()) {
        this.$emit('add-item', this.newItem)
        this.newItem = ''
      }
    }
  }
}
</script>