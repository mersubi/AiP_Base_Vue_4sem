<template>
  <div>
    <h1>Компоненты(57 - 70)</h1>

    <!-- 57. Введение -->
    <h2>57. Введение в компоненты</h2>
    <HelloWorld />

    <!-- 58. Создание дочерних компонентов -->
    <h2>58. Создание дочерних компонентов</h2>
    <UserCard name="Аня" age="22" />
    <UserCard name="Витя" age="30" />

    <!-- 59. Передача данных в компонент -->
    <h2>59. Передача данных в компонент</h2>
    <Product name="Телефон" price="35000" />
    <Product name="Книга" price="1200" />

    <!-- 60. Передача данных любого типа -->
    <h2>60. Передача данных любого типа</h2>
    <Message text="Привет, как дела?" color="blue" />
    <Message text="Это важное сообщение!" color="red" />

    <!-- 61. Передача свойств объекта -->
    <h2>61. Передача свойств объекта data</h2>
    <UserProfile :user="myUser" />

    <!-- 62. Указание типа пропсов -->
    <h2>62. Указание типа пропсов</h2>
    <Counter :start="5" />

    <!-- 63. Компоненты в цикле -->
    <h2>63. Создание компонентов в цикле</h2>
    <div v-for="item in goods" :key="item.id">
      <ProductCard :product="item" />
    </div>

    <!-- 64. Однонаправленный поток данных -->
    <h2>64. Однонаправленный поток данных</h2>
    <Parent />

    <!-- 65. Испускание событий -->
    <h2>65. Испускание событий</h2>
    <Emitter @my-event="sayHello" />

    <!-- 66. Параметры событий -->
    <h2>66. Параметры событий</h2>
    <ButtonParam @send="getValue" />

    <!-- 67. Испускание события в атрибуте -->
    <h2>67. Испускание события в атрибуте</h2>
    <ul>
      <Todo 
        v-for="(task, i) in tasks" 
        :key="i"
        :text="task"
        @remove="removeTask(i)"
      />
    </ul>

    <!-- 68. Реактивное удаление компонентов -->
    <h2>68. Реактивное удаление компонентов</h2>
    <DynamicList />

    <!-- 69. Реактивное редактирование компонентов -->
    <h2>69. Реактивное редактирование компонентов</h2>
    <EditableList />

    <!-- 70. Компонент для добавления данных -->
    <h2>70. Компонент для добавления данных</h2>
    <AddForm @add-item="addNewItem" />
    <ul>
      <li v-for="(item, i) in myList" :key="i">{{ item }}</li>
    </ul>

  </div>
</template>

<script>
import HelloWorld from './components/UserCard.vue'
import UserCard from './components/UserCard.vue'
import Product from './components/Product.vue'
import Message from './components/Message.vue'
import UserProfile from './components/UserProfile.vue'
import Counter from './components/Counter.vue'
import ProductCard from './components/ProductCard.vue'
import Parent from './components/Parent.vue'
import Emitter from './components/Emitter.vue'
import ButtonParam from './components/ButtonParam.vue'
import Todo from './components/Todo.vue'
import DynamicList from './components/DynamicList.vue'
import EditableList from './components/EditableList.vue'
import AddForm from './components/AddForm.vue'

export default {
  components: {
    HelloWorld, UserCard, Product, Message, UserProfile,
    Counter, ProductCard, Parent, Emitter, ButtonParam,
    Todo, DynamicList, EditableList, AddForm
  },

  data() {
    return {
      myUser: { name: 'Саша', age: 27, city: 'Москва' },
      goods: [
        { id: 1, name: 'Мышка', price: 1500 },
        { id: 2, name: 'Клавиатура', price: 3500 },
        { id: 3, name: 'Монитор', price: 12000 }
      ],
      tasks: ['Купить хлеб', 'Выучить Vue', 'Погулять с собакой'],
      myList: ['Первый элемент']
    }
  },

  methods: {
    sayHello() {
      alert('Привет от дочернего компонента!')
    },
    getValue(value) {
      alert('Получено число: ' + value)
    },
    removeTask(index) {
      this.tasks.splice(index, 1)
    },
    addNewItem(text) {
      this.myList.push(text)
    }
  }
}
</script>

<style>
h1, h2 { color: #2c3e50; }
div { margin-bottom: 30px; }
ul { padding-left: 20px; }
</style>