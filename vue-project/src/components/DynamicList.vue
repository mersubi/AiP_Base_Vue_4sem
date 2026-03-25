<template>
  <div>
    <button @click="add">Добавить элемент</button>
    <ul>
      <li v-for="(item, i) in list" :key="i">
        {{ item }}
        <button @click="remove(i)">×</button>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      list: ['Элемент 1', 'Элемент 2']
    }
  },
  methods: {
    add() {
      this.list.push('Новый элемент')
    },
    remove(i) {
      this.list.splice(i, 1)
    }
  }
}
</script>