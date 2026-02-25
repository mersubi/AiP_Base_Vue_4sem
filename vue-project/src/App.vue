<template>
  <div id="app">
    <h1>Модуль: Циклы</h1>

    <!-- Массивы в циклах -->
    <section>
      <hr>
      <h2>Массивы в циклах</h2>
      
      <!-- Задание 1 -->
      <div>
        <h3>Задание 1</h3>
        <div v-for="elem in items">
          {{ elem }}
        </div>
      </div>

      <!-- Задание 2 -->
      <div>
        <h3>Задание 2</h3>
        <div v-for="elem in items">
          {{ elem * elem }}
        </div>
      </div>

      <!-- Задание 3 -->
      <div>
        <h3>Задание 3</h3>
        <ul>
          <li v-for="elem in items">
            {{ elem }}
          </li>
        </ul>
      </div>
    </section>

    <!-- Атрибуты при переборе массивов -->
    <section>
      <hr>
      <h2>Атрибуты при переборе массивов</h2>
      
      <!-- Задание 1 -->
      <div>
        <h3>Задание 1</h3>
        <div v-for="inpValue in inputs">
          <input :value="inpValue">
        </div>
      </div>
    </section>

    <!-- Индексы в цикле v-for -->
    <section>
      <hr>
      <h2>Индексы в цикле v-for</h2>
      
      <!-- Задание 1 -->
      <div>
        <h3>Задание 1</h3>
        <ul>
          <li v-for="(elem, index) in items">
            {{ index + 1 }} - {{ elem }}
          </li>
        </ul>
      </div>
    </section>

    <!-- Перебор объектов в Vue -->
    <section>
      <hr>
      <h2>Перебор объектов в Vue</h2>
      
      <!-- Задание 1 -->
      <div>
        <h3>Задание 1</h3>
        <ul>
          <li v-for="salary in users">
            {{ salary }}
          </li>
        </ul>
      </div>

      <!-- Задание 2 -->
      <div>
        <h3>Задание 2</h3>
        <ul>
          <li v-for="(salary, user) in users">
            {{ user }} - {{ salary }}
          </li>
        </ul>
      </div>

      <!-- Задание 3 -->
      <div>
        <h3>Задание 3</h3>
        <ul>
          <li v-for="(salary, user, index) in users">
            {{ user }} - {{ salary }} - {{ index }}
          </li>
        </ul>
      </div>

      <!-- Задание 4 -->
      <div>
        <h3>Задание 4</h3>
        <ul>
          <li v-for="(salary, user, index) in users">
            {{ user }} - {{ salary }} - {{ index + 1 }}
          </li>
        </ul>
      </div>
    </section>

    <!-- Перебор группы тегов в Vue -->
    <section>
      <hr>
      <h2>Перебор группы тегов в Vue</h2>
      
      <!-- Задание 1 -->
      <div>
        <h3>Задание 1</h3>
        <div v-for="elem in groupItems">
          <p>{{ elem }}</p>
          <p class="divider"></p>
        </div>
      </div>

      <!-- Задание 2 -->
      <div>
        <h3>Задание 2</h3>
        <ul>
          <template v-for="elem in groupItems">
            <li>{{ elem }}</li>
            <li class="divider"></li>
          </template>
        </ul>
      </div>
    </section>

    <!-- Перебор массива объектов в Vue -->
    <section>
      <hr>
      <h2>Перебор массива объектов в Vue</h2>

      <!-- Задание 1 -->
      <div>
        <h3>Задание 1</h3>
        <ul>
          <li v-for="href in hrefs">
            <a :href="href.href">{{ href.text }}</a>
          </li>
        </ul>
      </div>

      <!-- Задание 2 -->
      <div>
        <h3>Задание 2</h3>
        <table>
          <tr v-for="product in products">
            <td>{{ product.name }}</td>
            <td>{{ product.price }}</td>
            <td>{{ product.quantity }}</td>
          </tr>
        </table>
      </div>
    </section>

    <!-- Цикл в диапазоне в Vue -->
    <section>
      <hr>
      <h2>Цикл в диапазоне в Vue</h2>
      
      <!-- Задание 1 -->
      <div>
        <h3>Задание 1</h3>
        <p v-for="num in 30">{{ num }}</p>
      </div>
    </section>

    <!-- Условия в циклах в Vue -->
    <section>
      <hr>
      <h2>Условия в циклах в Vue</h2>
      
      <!-- Задание 1 -->
      <div>
        <h3>Задание 1</h3>
        <ul>
          <template v-for="elem in nums">
            <li v-if="elem > 0">{{ elem }}</li>
          </template>
        </ul>
      </div>
    </section>

    <!-- Получение данных из массива объектов в Vue -->
    <section>
      <hr>
      <h2>Получение данных из массива объектов в Vue</h2>

      <!-- Задание 1 -->
      <div>
        <h3>Задание 1</h3>
        <ul>
          <li v-for="product in products">
            {{ product.name }} - {{ product.price }}
          </li>
        </ul>
      </div>

      <!-- Задание 2 -->
      <div>
        <h3>Задание 2</h3>
        <table>
          <tr v-for="product in products">
            <td>{{ product.name }}</td>
            <td>{{ product.price }}</td>
            <td>{{ product.quantity }}</td>
            <td>{{ product.price * product.quantity }}</td>
          </tr>
        </table>
      </div>
    </section>

    <!-- Реактивность массивов в Vue -->
    <section>
      <hr>
      <h2>Реактивность массивов в Vue</h2>

      <!-- Задание 1: Добавление элемента в конец -->
      <div>
        <h3>Задание 1</h3>
        <ul>
          <li v-for="elem in reactiveList">{{ elem }}</li>
        </ul>
        <button @click="addElement">Добавить элемент</button>
      </div>

      <!-- Задание 2: Удаление последнего элемента -->
      <div>
        <h3>Задание 2</h3>
        <button @click="removeLast">Удалить последний</button>
      </div>

      <!-- Задание 3: Удаление второго элемента -->
      <div>
        <h3>Задание 3</h3>
        <button @click="removeSecond">Удалить второй элемент</button>
      </div>

      <!-- Задание 4: Редактирование первого элемента -->
      <div>
        <h3>Задание 4</h3>
        <button @click="editFirst">Изменить первый элемент</button>
      </div>

      <!-- Задание 5: Сортировка по возрастанию -->
      <div>
        <h3>Задание 5</h3>
        <button @click="sortAsc">Сортировать по возрастанию</button>
      </div>

      <!-- Задание 6: Переворот массива -->
      <div>
        <h3>Задание 6</h3>
        <button @click="reverseList">Перевернуть массив</button>
      </div>
    </section>

  </div>
</template>

<script>
export default {
  data() {
    return {
      items: [1, 2, 3, 4, 5],
      inputs: ['text1', 'text2', 'text3'],
      users: {
        user1: '100$',
        user2: '200$',
        user3: '300$',
      },
      groupItems: [1, 2, 3],
      hrefs: [
        {href: '1.html', text: 'text1'},
        {href: '2.html', text: 'text2'},
        {href: '3.html', text: 'text3'},
      ],
      products: [
        { name: 'product1', price: 100, quantity: 5 },
        { name: 'product2', price: 200, quantity: 4 },
        { name: 'product3', price: 300, quantity: 3 },
      ],
      nums: [1, -2, 3, -4, 5],
      
      // Данные для "Реактивность массивов в Vue"
      reactiveList: [1, 5, 2, 4, 3]
    }
  },
  methods: {
    // Задание 1
    addElement: function() {
      this.reactiveList.push(6);
    },
    // Задание 2
    removeLast: function() {
      this.reactiveList.pop();
    },
    // Задание 3
    removeSecond: function() {
      this.reactiveList.splice(1, 1);
    },
    // Задание 4
    editFirst: function() {
      this.reactiveList[0] = '!';
    },
    // Задание 5
    sortAsc: function() {
      this.reactiveList.sort((a, b) => a - b);
    },
    // Задание 6
    reverseList: function() {
      this.reactiveList.reverse();
    }
  }
}
</script>

<style>
table {
  border-collapse: collapse;
}
td {
  border: 1px solid black;
  padding: 5px 10px;
}
.divider {
  border-bottom: 1px solid #ccc;
  margin: 5px 0;
  list-style-type: none;
}
#app {
  font-family: sans-serif;
  padding: 20px;
}
button {
  margin: 5px 0;
  display: block;
}
</style>