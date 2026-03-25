<template>
  <Child :message="parentMessage" />
</template>

<script>
import Child from './Child.vue'

export default {
  components: { Child },
  data() {
    return {
      parentMessage: 'Данные из родителя'
    }
  }
}
</script>