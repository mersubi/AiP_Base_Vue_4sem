<template>
  <div id="app">
    <h1>Модуль: Стили</h1>

    <!-- Страница 37: Работа с классами в Vue -->
    <section>
      <hr>
      <h2>Работа с классами в Vue (стр. 37)</h2>
      <!-- Задание: Дан массив классов. Примените эти классы к абзацу -->
      <p :class="cssClasses">Абзац с классами из переменной</p>
    </section>

    <!-- Страница 38: Объекты с классами в Vue -->
    <section>
      <hr>
      <h2>Объекты с классами в Vue (стр. 38)</h2>
      <!-- Задание: Примените класс done, если переменная isActive равна true -->
      <p :class="objec">Абзац с проверкой классов через объект</p>
    </section>

    <!-- Страница 39: Управление классами через методы -->
    <section>
      <hr>
      <h2>Управление классами (стр. 39)</h2>
      <!-- Задание: Сделайте кнопку, которая будет менять значение переменной на противоположное -->
      <button @click="pocaz">Скрыть текст</button>
      <button @click="ischez">Показать текст</button>
      <br><br>
      <button @click="togl">
        {{ objects.hidden ? "Показать текст" : "Скрыть текст" }}
      </button>
      
      <p :class="{ hidden: objects.hidden }">Текст, управляемый кнопками</p>
    </section>

    <!-- Страница 40: Условия в объектах классов -->
    <section>
      <hr>
      <h2>Условия в объектах (стр. 40)</h2>
      <!-- Задание: Примените класс active, если условие истинно -->
      <p :class="{ active: true, valid: false }">Абзац с заданными условиями классов</p>
    </section>

    <!-- Страница 41: Привязка условий к data -->
    <section>
      <hr>
      <h2>Привязка к данным (стр. 41)</h2>
      <!-- Задание: Примените классы, значения которых хранятся в data -->
      <p :class="{ valid: isValid, disabled: isDisabled }">Классы зависят от переменных isValid и isDisabled</p>
    </section>

    <!-- Страница 42: Атрибут style в Vue -->
    <section>
      <hr>
      <h2>Атрибут style (стр. 42)</h2>
      <!-- Задание 1: Покрасьте текст в зеленый цвет, а его фон — в желтый -->
      <p :style="{ color: 'green', backgroundColor: 'yellow' }">
        Зеленый текст на желтом фоне
      </p>
      <!-- Задание 2: Сделайте текст жирным и курсивным -->
      <p :style="{ fontWeight: 'bold', fontStyle: 'italic' }">
        Жирный курсивный текст
      </p>
    </section>
  </div>
</template>

<script>
export default {
  data() {
    return {
      // Стр. 37: Строка с именами классов
      cssClasses: "text_red text_bold",

      // Стр. 38: Объект состояний классов
      objec: {
        done: true,
        selected: false,
      },

      // Стр. 39: Состояние видимости
      objects: {
        hidden: false,
      },

      // Стр. 41: Булевы переменные для условий
      isValid: true,
      isDisabled: true,
    };
  },
  methods: {
    // Методы управления классами (Стр. 39)
    pocaz: function () {
      this.objects.hidden = true;
    },
    ischez: function () {
      this.objects.hidden = false;
    },
    togl: function () {
      this.objects.hidden = !this.objects.hidden;
    }
  }
};
</script>

<style>
/* Определение CSS классов для заданий */
.text_red {
  color: red;
}
.text_bold {
  font-weight: bold;
}
.hidden {
  display: none;
}
.active {
  color: blue;
}
.done {
  text-decoration: line-through;
}
.valid {
  border: 2px solid green;
  padding: 5px;
}
.disabled {
  opacity: 0.5;
  background-color: #f0f0f0;
}

#app {
  font-family: sans-serif;
  padding: 20px;
}
section {
  margin-bottom: 25px;
}
button {
  background-color: #42b983;
  color: white;
  border: none;
  padding: 8px 15px;
  margin-right: 10px;
  cursor: pointer;
  border-radius: 4px;
}
button:hover {
  background-color: #33a06f;
}
h2 {
  font-size: 1.2rem;
  color: #2c3e50;
}
</style>