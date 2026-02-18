<script>
export default {
  data() {
    return {
      name: 'john',
      surn: 'snow', 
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
    cost: 35,
    amount: 3,
    hrefYt: "https://www.youtube.com/",
    }
  },
  computed: {
	full: function() {
		return this.name + ' ' + this.surn;
	},
  price: function() {
		return this.cost * this.amount;
	},
  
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
  changeCost: function(){
    this.cost =77;
  },
  changeCostumn: function() {
		this.cost = this.cost * 6;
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
  <div><p>15 задание:</p></div>
  <p>{{ name }}</p>
	<p>{{ surn }}</p>
	<p>{{ full }}</p>
  <p>Изначально Cost = 35, amount = 3</p>
  <p>если менять Cost = {{ cost }}, amount = {{ amount }}</p>
  <p>Цена {{ price }}</p>
  <div><button @click="changeCost">поменять Cost на 77</button></div>
  <div> неработающая ссылка <a @click.prevent :href="hrefYt">you tube</a></div>
  <div>срабатывает 1 раз<button @click.once="changeCostumn">умножить на 6 cost</button></div>
  </div>
  
</template>

