<script setup lang="ts">
import TodoList from './todo-list/index.vue'
</script>

<template>
  <div class="card">
    <TodoList></TodoList>
  </div>
</template>

<style scoped>
.card {
  padding: 20px;
  background-color: #f5f5f5;
  border-radius: 8px;
  margin-top: 20px;
}
</style>
