<script setup>
defineProps({
  task: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['toggle-task', 'delete-task'])
</script>

<template>
  <li class="task-item">
    <span
      class="task-text"
      :class="{ completed: task.completed }"
      @click="emit('toggle-task', task)"
    >
      {{ task.text }}
    </span>

    <button
      type="button"
      class="delete-button"
      @click="emit('delete-task', task.id)"
    >
      Видалити
    </button>
  </li>
</template>

<style scoped>
.task-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  padding: 14px 16px;
  margin-bottom: 10px;
  border: 1px solid #e5e5e5;
  border-radius: 14px;
  background-color: #fafafa;
}

.task-text {
  cursor: pointer;
  flex: 1;
}

.completed {
  text-decoration: line-through;
  color: #999;
}

.delete-button {
  background-color: #ff5c5c;
  padding: 8px 14px;
  font-size: 14px;
}

.delete-button:hover {
  background-color: #e54848;
}

button {
  cursor: pointer;
  border: none;
  border-radius: 14px;
  color: white;
  transition: 0.2s;
}
</style>