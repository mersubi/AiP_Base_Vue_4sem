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
    text1: 'xxx',
    }
  },
  methods: {
	d: function() {
	  const currentDate = new Date().toLocaleDateString();
      alert(currentDate);
	},
	s: function(){
		alert(this.num1 + this.num2)
	},
  getDayName(dayNumber) {
      const days = ['Воскресенье', 'Понедельник', 'Вторник', 'Среда', 'Четверг', 'Пятница', 'Суббота'];
      
      if (dayNumber < 0 || dayNumber > 6) {
        return 'Неверный номер дня';
      }
      
      return days[dayNumber];
    },
  showDay: function() {
      const today = new Date();
      const dayNumber = today.getDay(); // 0-6 (0 - воскресенье, 1 - понедельник и т.д.)
      
      const dayName = this.getDayName(dayNumber);
      
      alert(`Сегодня: ${dayName}`);
    },
    show: function(str) {
		  alert(str);
	},
  kv: function(num6){
    const numkv = num6*num6;
    alert(numkv);
  },
  change: function(){
    this.text1 ='yyy';
  },
  change1: function(){
    this.text1 ='ddd';
  },
  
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
	<button @click="d">Текущая Дата</button>
	<button @mouseover="d">Наведите курсор</button>
	<!-- {{ s() }} -->
  <div><button @click="showDay">Показать текущий день недели</button></div>
  <!-- {{ kv(6) }} -->
  <div><button @click="kv(2)">квадрат 2</button><button @click="kv(3)">квадрат 3</button></div>
  <div>текст для проверки динамичности = {{ text1 }}. изначально xxx</div>
  <div><button @click="change">поменять текст</button><button @click="change1">поменять текст ещё раз</button></div>
  </div>
</template>

