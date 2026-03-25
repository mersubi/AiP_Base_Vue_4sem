<template>
  <div>
    <h3>Имя: {{ name }}</h3>
    <p>Возраст: {{ age }} лет</p>
  </div>
</template>

<script>
export default {
  props: ['name', 'age']
}
</script>