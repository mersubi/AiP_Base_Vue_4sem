<template>
  <div id="app" class="container">
      <header class="header">
          <h1>Планировщик недели</h1>
          <p class="subtitle">Распределите задачи по дням</p>
      </header>

      <!-- Форма добавления -->
      <div class="form-block">
          <input type="text" v-model="newTaskText" @keyup.enter="addTask" placeholder="Что нужно сделать?">
          <select v-model="selectedDay">
              <option v-for="(day, index) in days" :key="index" :value="index">
                  {{ day }}
              </option>
          </select>
          <button class="add-btn" @click="addTask">Добавить</button>
      </div>

      <!-- Сетка колонок -->
      <div class="columns-grid">
          <div v-for="(dayName, dayIndex) in days" :key="dayIndex" class="column">
              <div class="column-header">
                  <h2>{{ dayName }}</h2>
              </div>

              <div class="task-list">
                  <!-- Вывод задач через v-for -->
                  <div v-for="task in tasks" :key="task.id">
                      <div v-if="task.dayIndex === dayIndex" class="task-card"
                          :class="{ 'is-completed': task.completed }">
                          <span class="task-text">{{ task.text }}</span>

                          <div class="controls">
                              <div class="move-btns">
                                  <button class="btn-sm check-btn" @click="toggleComplete(task)" title="Выполнено">
                                      {{ task.completed ? '✓' : '○' }}
                                  </button>
                                  <button class="btn-sm" @click="moveLeft(task)" title="На день назад">←</button>
                                  <button class="btn-sm" @click="moveRight(task)" title="На день вперед">→</button>
                              </div>
                              <button class="del-btn" @click="removeTask(task.id)" title="Удалить задачу">×</button>
                          </div>
                      </div>
                  </div>

                  <!-- Условие "Пусто" -->
                  <p v-if="isDayEmpty(dayIndex)" class="empty-text">Нет планов</p>
              </div>
          </div>
      </div>
  </div>
</template>

<script>
  export default {
      data() {
          return {
              days: [
                  'Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс'
              ],
              tasks: [
                  { id: 1, text: 'Помыть машину', dayIndex: 0, completed: false },
                  { id: 2, text: 'Купить хлеб', dayIndex: 2, completed: true },
                  { id: 3, text: 'Сделать ДЗ по Vue', dayIndex: 4, completed: false }
              ],
              newTaskText: '',
              selectedDay: 0
          }
      },
      methods: {
          addTask() {
              if (this.newTaskText.trim() !== '') {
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
              if (task.dayIndex > 0) {
                  task.dayIndex--;
              } else {
                  task.dayIndex = 6;
              }
          },
          moveRight(task) {
              if (task.dayIndex < 6) {
                  task.dayIndex++;
              } else {
                  task.dayIndex = 0;
              }
          },
          isDayEmpty(dayIndex) {
              return !this.tasks.some(task => task.dayIndex === dayIndex);
          }
      }
  }
</script>

<style scoped>
  /* Основной контейнер занимает 100% ширины с небольшими отступами */
  .container {
      width: 100%;
      max-width: 100%;
      margin: 0;
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      color: #2c3e50;
      padding: 20px;
      box-sizing: border-box;
  }

  .header {
      text-align: center;
      margin-bottom: 20px;
  }

  .subtitle {
      color: #7f8c8d;
      margin-top: -5px;
  }

  /* Стили формы */
  .form-block {
      background: white;
      padding: 15px;
      border-radius: 12px;
      margin-bottom: 20px;
      box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
      display: flex;
      justify-content: center;
      gap: 10px;
      flex-wrap: wrap;
  }

  input,
  select {
      padding: 10px 15px;
      border: 1px solid #ddd;
      border-radius: 8px;
      outline: none;
  }

  .add-btn {
      cursor: pointer;
      background: #42b983;
      color: white;
      border: none;
      border-radius: 8px;
      padding: 10px 20px;
      font-weight: bold;
  }

  /* Сетка колонок на всю ширину экрана */
  .columns-grid {
      display: grid;
      /* 7 колонок, каждая занимает равную часть (1/7) */
      grid-template-columns: repeat(7, 1fr);
      gap: 15px;
      align-items: start;
      width: 100%;
  }

  .column {
      background: #f8f9fa;
      border-radius: 10px;
      min-height: 600px;
      border: 1px solid #e9ecef;
      display: flex;
      flex-direction: column;
      transition: all 0.3s ease;
  }

  .column-header {
      background: #fff;
      padding: 15px 10px;
      border-bottom: 2px solid #42b983;
      border-top-left-radius: 10px;
      border-top-right-radius: 10px;
  }

  .column h2 {
      text-align: center;
      font-size: 16px;
      margin: 0;
      color: #42b983;
      text-transform: uppercase;
      letter-spacing: 1px;
  }

  .task-list {
      padding: 10px;
      flex-grow: 1;
  }

  /* Карточка задачи */
  .task-card {
      background: white;
      padding: 12px;
      margin-bottom: 10px;
      border-radius: 8px;
      border-left: 4px solid #42b983;
      box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
  }

  .task-card.is-completed {
      background-color: #e8f5e9;
      border-left-color: #2e7d32;
      opacity: 0.8;
  }

  .is-completed .task-text {
      text-decoration: line-through;
      color: #757575;
  }

  .task-text {
      margin-bottom: 12px;
      display: block;
      font-size: 14px;
      line-height: 1.4;
      word-wrap: break-word;
  }

  .controls {
      display: flex;
      justify-content: space-between;
      align-items: center;
  }

  .btn-sm {
      background: #f1f3f5;
      border: none;
      border-radius: 4px;
      padding: 4px 8px;
      font-size: 12px;
      cursor: pointer;
      transition: background 0.2s;
  }

  .btn-sm:hover {
      background: #e9ecef;
  }

  .check-btn {
      color: #42b983;
      font-weight: bold;
  }

  .is-completed .check-btn {
      background: #42b983;
      color: white;
  }

  .del-btn {
      background: transparent;
      color: #adb5bd;
      border: none;
      font-size: 20px;
      cursor: pointer;
      padding: 0 5px;
  }

  .del-btn:hover {
      color: #fa5252;
  }

  .empty-text {
      color: #adb5bd;
      font-style: italic;
      text-align: center;
      margin-top: 30px;
      font-size: 13px;
  }

  /* Адаптивность для средних и маленьких экранов */
  @media (max-width: 1400px) {
      .columns-grid {
          grid-template-columns: repeat(4, 1fr);
      }
  }

  @media (max-width: 992px) {
      .columns-grid {
          grid-template-columns: repeat(2, 1fr);
      }
  }

  @media (max-width: 600px) {
      .columns-grid {
          grid-template-columns: 1fr;
      }
  }
</style>