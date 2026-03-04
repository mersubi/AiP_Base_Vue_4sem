<template>
  <div id="app">
      <h1>Планировщик</h1>

      <!-- простая форма -->
      <div>
          <input v-model="newTaskText" @keyup.enter="addTask" placeholder="Задача">
          <select v-model="selectedDay">
              <option v-for="(day, index) in days" :key="index" :value="index">
                  {{ day }}
              </option>
          </select>
          <button @click="addTask">Добавить</button>
      </div>

      <!-- cписок по дням -->
      <div v-for="(dayName, dayIndex) in days" :key="dayIndex">
          <h3>{{ dayName }}</h3>
          <ul>

              <template v-for="task in tasks">
                  <li v-if="task.dayIndex === dayIndex" :key="task.id">
                      <span :style="{ textDecoration: task.completed ? 'line-through' : 'none' }">
                          {{ task.text }}
                      </span>
                      <button @click="toggleComplete(task)">{{ task.completed ? 'Undo' : 'OK' }}</button>
                      <button @click="moveLeft(task)">←</button>
                      <button @click="moveRight(task)">→</button>
                      <button @click="removeTask(task.id)">×</button>
                  </li>
              </template>
              <li v-if="isDayEmpty(dayIndex)">Пусто</li>
          </ul>
      </div>
  </div>
</template>

<script>
  export default {
      data() {
          return {
              days: ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс'],
              tasks: [
                  { id: 1, text: 'Помыть машину', dayIndex: 0, completed: false },
                  { id: 2, text: 'Купить хлеб', dayIndex: 2, completed: true }
              ],
              newTaskText: '',
              selectedDay: 0
          }
      },
      methods: {
          addTask() {
              if (this.newTaskText.trim()) {
                  this.tasks.push({
                      id: Date.now(),
                      text: this.newTaskText,
                      dayIndex: Number(this.selectedDay),
                      completed: false
                  });
                  this.newTaskText = '';
              }
          },
          removeTask(id) {
              this.tasks = this.tasks.filter(t => t.id !== id);
          },
          toggleComplete(task) {
              task.completed = !task.completed;
          },
          moveLeft(task) {
              task.dayIndex = task.dayIndex > 0 ? task.dayIndex - 1 : 6;
          },
          moveRight(task) {
              task.dayIndex = task.dayIndex < 6 ? task.dayIndex + 1 : 0;
          },
          isDayEmpty(dayIndex) {
              return !this.tasks.some(task => task.dayIndex === dayIndex);
          }
      }
  }
</script>

<style>
  #app {
      font-family: sans-serif;
      padding: 10px;
  }

  ul {
      list-style: none;
      padding: 0;
  }

  li {
      margin-bottom: 5px;
  }

  button {
      margin-left: 5px;
      cursor: pointer;
  }

  h3 {
      border-bottom: 1px solid #ccc;
      margin-top: 20px;
  }
</style>