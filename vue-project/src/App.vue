<template>
  <div id="app">
    <h1>Модуль: Формы</h1>

    <!-- Страница 43: Работа с input и textarea -->
    <section>
      <hr>
      <h2>Работа с input и textarea (стр. 43)</h2>
      
      <!-- Задание 1: Вывод текста из input -->
      <div>
        <h3>Задание 1</h3>
        <input v-model="masseg" placeholder="Введите текст">
        <p>{{ masseg }}</p>
      </div>

      <!-- Задание 2: Текст в верхнем регистре через функцию -->
      <div>
        <h3>Задание 2</h3>
        <p>{{ t(masseg) }}</p>
      </div>

      <!-- Задание 3: Возведение числа в квадрат -->
      <div>
        <h3>Задание 3</h3>
        <input v-model="num" type="number" placeholder="Введите число">
        <p>Квадрат: {{ cvad(num) }}</p>
      </div>
    </section>

    <!-- Страница 44: Работа с кнопками и формами -->
    <section>
      <hr>
      <h2>Обработка данных (стр. 44)</h2>
      
      <!-- Задание 1: Сумма двух чисел -->
      <div>
        <h3>Задание 1: Сумма</h3>
        <input type="text" v-model="num_1">
        <input type="text" v-model="num_2">
        <button @click="fun_44_1">Рассчитать сумму</button>
        <p>Результат: {{ sum_num }}</p>
      </div>

      <!-- Задание 2: Обмен значениями -->
      <div>
        <h3>Задание 2: Обмен</h3>
        <input v-model="text_1">
        <input v-model="text_2">
        <button @click="mena">Поменять местами</button>
      </div>

      <!-- Задание 3: Разделение ФИО -->
      <div>
        <h3>Задание 3: Разделение ФИО</h3>
        <input type="text" v-model="fio" placeholder="Фамилия Имя Отчество">
        <button @click="razdel">Разделить</button>
        <p>Имя: {{ nam }}</p>
        <p>Фамилия: {{ lastnam }}</p>
        <p>Отчество: {{ fazernam }}</p>
      </div>

      <!-- Задание 4: Список из textarea -->
      <div>
        <h3>Задание 4: Список из текста</h3>
        <textarea v-model="textre" placeholder="Введите слова через пробел"></textarea>
        <button @click="spisoc">Создать список</button>
        <ul>
          <li v-for="i in masivchik">{{ i }}</li>
        </ul>
      </div>
    </section>

    <!-- Страница 45-48: Чекбоксы -->
    <section>
      <hr>
      <h2>Работа с чекбоксами (стр. 45-48)</h2>
      
      <!-- Задание: Показ/скрытие по чекбоксу -->
      <div>
        <h3>Задание 1</h3>
        <input type="checkbox" v-model="check">
        <p v-if="check">Этот текст виден, когда чекбокс отмечен</p>
      </div>

      <!-- Задание: Группа чекбоксов (языки) -->
      <div>
        <h3>Задание 2: Языки</h3>
        <p>Выберите языки, которые вы знаете:</p>
        <label><input type="checkbox" v-model="arr_2" value="английский"> Английский</label>
        <label><input type="checkbox" v-model="arr_2" value="немецкий"> Немецкий</label>
        <label><input type="checkbox" v-model="arr_2" value="русский"> Русский</label>
        <p>Вы знаете: {{ arr_2.join(', ') }}</p>
      </div>
    </section>

    <!-- Страница 49-50: Селекты -->
    <section>
      <hr>
      <h2>Работа с селектами (стр. 49-50)</h2>
      
      <!-- Задание 1: Выбор страны -->
      <div>
        <h3>Задание 1</h3>
        <select v-model="selected">
          <option disabled>Выберите страну</option>
          <option>Россия</option>
          <option>Америка</option>
          <option>Германия</option>
        </select>
        <p>Выбрана страна: {{ selected }}</p>
      </div>

      <!-- Задание 2: Дата рождения через селекты -->
      <div>
        <h3>Задание 2: Дата</h3>
        <select v-model="selected_2">
          <option v-for="i in mas_day">{{ i }}</option>
        </select>
        <select v-model="selected_3">
          <option v-for="i in mas_months">{{ i }}</option>
        </select>
        <select v-model="selected_4">
          <option v-for="i in mas_year">{{ i }}</option>
        </select>
        <p>Дата: {{ selected_2 }} {{ selected_3 }} {{ selected_4 }}</p>
      </div>
    </section>

    <!-- Страница 51-52: Модификаторы и атрибуты -->
    <section>
      <hr>
      <h2>Блокировка и модификаторы (стр. 51-52)</h2>
      
      <!-- Задание: Блокировка инпута -->
      <div>
        <h3>Задание 1 (Блокировка)</h3>
        <button @click="rebinn">Переключить доступ</button>
        <input type="checkbox" v-model="rebin">
        <input type="text" :disabled="rebin" placeholder="Заблокированный инпут">
      </div>

      <!-- Задание: Клавиша Enter -->
      <div>
        <h3>Задание 2 (Enter)</h3>
        <input 
          type="text" 
          v-model="inputText" 
          @keyup.enter="displayEnteredText" 
          placeholder="Напишите и нажмите Enter"
        >
        <p v-if="displayedText">Результат: {{ displayedText }}</p>
      </div>

      <!-- Задание: Модификаторы мыши -->
      <div>
        <h3>Задание 3 (Кнопки мыши)</h3>
        <button 
          @click.left="handleMouseButton('Левая')" 
          @click.middle="handleMouseButton('Средняя')" 
          @right-click.prevent="handleMouseButton('Правая')"
          @contextmenu.prevent="handleMouseButton('Правая')"
        >
          Кликни любой кнопкой
        </button>
        <p>Нажата: {{ mouseButton }}</p>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  data() {
    return {
      masseg: "",
      num: 0,
      num_1: 0,
      num_2: 0,
      sum_num: 0,
      text_1: "",
      text_2: "",
      fio: "",
      nam: "",
      lastnam: "",
      fazernam: "",
      textre: "",
      masivchik: [],
      check: true,
      arr_2: [],
      selected: "Россия",
      selected_2: 1,
      selected_3: "Январь",
      selected_4: 2024,
      mas_day: Array.from({ length: 31 }, (_, i) => i + 1),
      mas_months: [
        "Январь", "Февраль", "Март", "Апрель", "Май", "Июнь",
        "Июль", "Август", "Сентябрь", "Октябрь", "Ноябрь", "Декабрь",
      ],
      mas_year: Array.from({ length: 27 }, (_, i) => 2000 + i),
      rebin: false,
      inputText: "",
      displayedText: "",
      mouseButton: "",
    };
  },
  methods: {
    t(m) {
      return m.toUpperCase();
    },
    cvad(num) {
      return num * num;
    },
    fun_44_1() {
      this.sum_num = Number(this.num_1) + Number(this.num_2);
    },
    mena() {
      let temp = this.text_1;
      this.text_1 = this.text_2;
      this.text_2 = temp;
    },
    razdel() {
      let parts = this.fio.split(" ");
      this.lastnam = parts[0] || "";
      this.nam = parts[1] || "";
      this.fazernam = parts[2] || "";
    },
    spisoc() {
      this.masivchik = this.textre.split(" ").filter(word => word !== "");
    },
    rebinn() {
      this.rebin = !this.rebin;
    },
    displayEnteredText() {
      this.displayedText = this.inputText;
    },
    handleMouseButton(button) {
      this.mouseButton = button;
    }
  }
};
</script>

<style>
#app {
  font-family: sans-serif;
  padding: 30px;
  max-width: 800px;
  margin: 0 auto;
  line-height: 1.6;
}
section {
  margin-bottom: 40px;
}
h1 { color: #2c3e50; text-align: center; }
h2 { color: #42b983; border-left: 5px solid #42b983; padding-left: 10px; }
h3 { color: #7f8c8d; font-size: 1rem; margin-top: 20px; }
hr { border: 0; border-top: 1px solid #eee; margin: 20px 0; }
input[type="text"], input[type="number"], textarea, select {
  padding: 8px;
  margin: 5px 0;
  border: 1px solid #ccc;
  border-radius: 4px;
  display: block;
  width: 100%;
  box-sizing: border-box;
}
button {
  background-color: #42b983;
  color: white;
  border: none;
  padding: 10px 15px;
  border-radius: 4px;
  cursor: pointer;
  margin: 5px 0;
}
button:hover { background-color: #3aa876; }
label { display: block; margin: 5px 0; cursor: pointer; }
ul { background: #f9f9f9; padding: 15px 30px; border-radius: 4px; }
</style>