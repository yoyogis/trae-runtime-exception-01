<template>
  <div class="todo-app">
    <h2>Todo List</h2>
    
    <input 
      v-todoFocus 
      v-model="newTodo" 
      placeholder="添加新任务"
      @keyup.enter="addTodo"
    >
    
    <button @click="addTodo">添加</button>
    
    <ul>
      <li v-for="(todo, index) in todos" :key="index">
        <TodoItem :text="todo.text"></TodoItem>
        <button @click="removeTodo(index)">删除</button>
      </li>
    </ul>
  </div>
</template>

<script setup lang="tsx">
import { ref, defineComponent } from 'vue'

// 任务列表数据
const todos = ref<{ text: string }[]>([
  { text: '学习Vue3' },
  { text: '修复错误' }
])

const newTodo = ref<string>('')

// 添加任务
const addTodo = () => {
  if (newTodo.value.trim()) {
    todos.value.push({ text: newTodo.value })
    newTodo.value = ''
  }
}

// 删除任务
const removeTodo = (index: number) => {
  todos.value.splice(index, 1)
}

// 任务项组件
const TodoItem = defineComponent({
  props: { 
    text: String 
  },
  setup(props) {
    return () => <div>{props.text}</div>
  }
})
</script>

<style>
.todo-app {
  max-width: 500px;
  margin: 20px auto;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

input {
  padding: 8px;
  width: 300px;
  margin-right: 10px;
}

button {
  padding: 8px 16px;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background-color: #359e75;
}

ul {
  list-style: none;
  padding: 0;
  margin-top: 20px;
}

li {
  padding: 8px;
  margin: 5px 0;
  background-color: #f5f5f5;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>