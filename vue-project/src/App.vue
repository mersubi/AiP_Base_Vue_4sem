<template>
  <div id="app">
    <!-- Задание 1 -->
    <div>
      <h2>Задание 1</h2>
      <p v-if="visible">Первый абзац</p>
      <p v-if="!hidden">Второй абзац</p>
    </div>

    <hr>

    <!-- Задание 2 -->
    <div>
      <h2>Задание 2</h2>
      <p v-if="status">Текст абзаца</p>
      <button v-if="!status" @click="show">Показать</button>
      <button v-if="status" @click="hide">Скрыть</button>
    </div>

    <hr>

    <!-- Задание 3 -->
    <div>
      <h2>Задание 3</h2>
      <div>
        <button @click="toggle1">Toggle 1</button>
        <p v-if="visible1">Текст 1</p>
      </div>

      <div>
        <button @click="toggle2">Toggle 2</button>
        <p v-if="visible2">Текст 2</p>
      </div>

      <div>
        <button @click="toggle3">Toggle 3</button>
        <p v-if="visible3">Текст 3</p>
      </div>
    </div>

    <hr>

    <!-- Задание 4 -->
    <div>
      <h2>Задание 4</h2>
      <div>
        <button @click="tglText1">
          {{ isVisibleText1 ? 'скрыть' : 'показать' }}
        </button>
        <p v-if="isVisibleText1">Абзац 1</p>
      </div>

      <div>
        <button @click="tglText2">
          {{ isVisibleText2 ? 'скрыть' : 'показать' }}
        </button>
        <p v-if="isVisibleText2">Абзац 2</p>
      </div>

      <div>
        <button @click="tglText3">
          {{ isVisibleText3 ? 'скрыть' : 'показать' }}
        </button>
        <p v-if="isVisibleText3">Абзац 3</p>
      </div>
    </div>

    <hr>

    <!-- Задание 5 -->
    <div>
      <h2>Задание 5</h2>
      <p v-if="isAdmin">Вы видите этот текст, так как вы админ</p>
      <p v-else>Вы видите этот текст, так как вы гость</p>
      <button @click="toggleAdmin">Сменить статус (isAdmin)</button>
    </div>

    <hr>

    <!-- Задание 6 -->
    <div>
      <h2>Задание 6</h2>
      <p v-if="day === 1">Понедельник</p>
      <p v-if="day === 2">Вторник</p>
      <p v-if="day === 3">Среда</p>
      <p v-if="day === 4">Четверг</p>
      <p v-if="day === 5">Пятница</p>
      <p v-if="day === 6">Суббота</p>
      <p v-if="day === 7">Воскресенье</p>
      <button @click="nextDay">Следующий день</button>
    </div>

    <hr>

    <!-- Задание 7 -->
    <div>
      <h2>Задание 7</h2>
      <p v-if="age <= 18">подросток</p>
      <p v-else-if="age >= 19 && age <= 25">молодой человек</p>
      <p v-else>мужчина</p>
      <input type="number" v-model.number="age">
    </div>

    <hr>

    <!-- Задание 8 -->
    <div>
      <h2>Задание 8</h2>
      <template v-if="isGroupVisible">
        <p>Первый абзац группы</p>
        <p>Второй абзац группы</p>
        <p>Третий абзац группы</p>
      </template>
      <button @click="toggleGroup">
        {{ isGroupVisible ? 'Скрыть группу' : 'Показать группу' }}
      </button>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      visible: true,
      hidden: false,
      status: false,
      visible1: false,
      visible2: false,
      visible3: false,
      isVisibleText1: false,
      isVisibleText2: false,
      isVisibleText3: false,
      isAdmin: true,
      day: 3,
      age: 25,
      isGroupVisible: true
    }
  },
  methods: {
    show: function() { this.status = true; },
    hide: function() { this.status = false; },
    toggle1: function() { this.visible1 = !this.visible1; },
    toggle2: function() { this.visible2 = !this.visible2; },
    toggle3: function() { this.visible3 = !this.visible3; },
    tglText1: function() { this.isVisibleText1 = !this.isVisibleText1; },
    tglText2: function() { this.isVisibleText2 = !this.isVisibleText2; },
    tglText3: function() { this.isVisibleText3 = !this.isVisibleText3; },
    toggleAdmin: function() { this.isAdmin = !this.isAdmin; },
    nextDay: function() {
      this.day = this.day < 7 ? this.day + 1 : 1;
    },
    toggleGroup: function() {
      this.isGroupVisible = !this.isGroupVisible;
    }
  }
}
</script>

<style>
#app { font-family: sans-serif; margin: 20px; }
button { margin: 5px 0; display: block; }
input { display: block; margin-top: 10px; }
hr { margin: 20px 0; }

</style>