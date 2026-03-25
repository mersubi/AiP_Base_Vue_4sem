<template>
  <div>
    <p>Имя: {{ user.name }}</p>
    <p>Возраст: {{ user.age }}</p>
    <p>Город: {{ user.city }}</p>
  </div>
</template>

<script>
export default {
  props: ['user']
}
</script>