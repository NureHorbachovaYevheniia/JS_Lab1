<script setup>
import { ref, computed } from 'vue'
import TaskList from './components/TaskList.vue'

const tasks = ref([])
const newTask = ref('')
const filter = ref('all')

function addTask() {
  const taskText = newTask.value.trim()

  if (taskText === '') {
    return
  }

  tasks.value.push({
    id: Date.now(),
    text: taskText,
    completed: false
  })

  newTask.value = ''
}

function toggleTask(task) {
  task.completed = !task.completed
}

function deleteTask(id) {
  tasks.value = tasks.value.filter(task => task.id !== id)
}

const filteredTasks = computed(() => {
  if (filter.value === 'active') {
    return tasks.value.filter(task => !task.completed)
  }

  if (filter.value === 'completed') {
    return tasks.value.filter(task => task.completed)
  }

  return tasks.value
})
</script>

<template>
  <main class="app">
    <h1>To-Do List</h1>

    <form class="task-form" @submit.prevent="addTask">
      <input
        v-model="newTask"
        type="text"
        placeholder="Введіть нову задачу"
      />

      <button type="submit">
        Додати
      </button>
    </form>

    <div class="filters">
      <button
        type="button"
        :class="{ active: filter === 'all' }"
        @click="filter = 'all'"
      >
        Усі
      </button>

      <button
        type="button"
        :class="{ active: filter === 'active' }"
        @click="filter = 'active'"
      >
        Активні
      </button>

      <button
        type="button"
        :class="{ active: filter === 'completed' }"
        @click="filter = 'completed'"
      >
        Виконані
      </button>
    </div>

    <TaskList
      :tasks="filteredTasks"
      @toggle-task="toggleTask"
      @delete-task="deleteTask"
    />
  </main>
</template>

<style scoped>
.app {
  max-width: 700px;
  margin: 60px auto;
  padding: 30px;
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
}

.task-form {
  display: flex;
  gap: 10px;
  margin-top: 25px;
}

input {
  flex: 1;
  padding: 12px 16px;
  font-size: 16px;
  border: 1px solid #ddd;
  border-radius: 14px;
  outline: none;
}

input:focus {
  border-color: #6c63ff;
}

button {
  padding: 12px 22px;
  font-size: 16px;
  cursor: pointer;
  border: none;
  border-radius: 14px;
  background-color: #6c63ff;
  color: white;
  transition: 0.2s;
}

button:hover {
  background-color: #5750d9;
}

.filters {
  display: flex;
  gap: 10px;
  margin-top: 20px;
}

.filters button {
  flex: 1;
  background-color: #f1f1f1;
  color: #333;
}

.filters button:hover {
  background-color: #e2e2e2;
}

.filters button.active {
  background-color: #6c63ff;
  color: white;
}
</style>