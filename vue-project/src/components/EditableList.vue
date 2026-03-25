<template>
  <div>
    <ul>
      <li v-for="(item, i) in list" :key="i">
        <input v-model="list[i]" />
        <button @click="remove(i)">Удалить</button>
      </li>
    </ul>
    <button @click="add">Добавить</button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      list: ['Яблоко', 'Банан']
    }
  },
  methods: {
    add() {
      this.list.push('')
    },
    remove(i) {
      this.list.splice(i, 1)
    }
  }
}
</script>