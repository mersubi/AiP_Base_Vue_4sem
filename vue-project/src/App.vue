<script>
export default {
  data() {
    return {
      name: 'john',
      surn: 'smith', 
      text: 'page',
      href: 'page.html',
      var1: 1,
      var2: 2,
      num: 5,
      num1: 1,
      num2: 2,
      num3: 3,
      arr: ['x', 'y', 'z'],
	  obj: {x: 1, y: 2, z: 3},
    }
  },
  methods: {
	d: function() {
	  const currentDate = new Date().toLocaleDateString();
      alert(currentDate);
	},
	s: function(){
		alert(this.num1 + this.num2)
	}
}
}
</script>

<template>
  <div>
    <h1>Решение основного учебника Vue на <a href= https://code.mu/ru/javascript/framework/vue/book/prime/>code.mu</a></h1>
    <h2>1 модуль</h2>
    <h3>Selamunaleykum Dunya!</h3>
    <div>{{ name }}</div>
    <div>{{ surn }}</div>
    
    <a :href="href">{{ text }}</a>
    
    <div>{{ var1 + var2 }}</div>
    <div>квадрат {{num}} = {{ num * num }}</div>
    <div>summa 4isel = {{ num1 + num2 + num3 }}</div>
    <p>{{ arr[0] }}</p>
	<p>{{ arr[1] }}</p>
	<p>{{ arr[2] }}</p>
	<p>{{ obj.x + obj.y + obj.z }}</p>
	<button v-on:click="d">Текущая Дата</button>
	<button @mouseover="d">Наведите курсор</button>
	{{ s() }}
  </div>
</template>

