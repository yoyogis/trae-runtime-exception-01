<script setup lang="ts">
import { ref } from 'vue'
import UserList from './user-list/index.vue'

defineProps<{ msg: string }>()

// 示例用户数据
const users = ref([
  {
    id: '1',
    username: '张三',
    email: 'zhangsan@example.com',
    age: 28,
    company: '阿里巴巴',
    position: '前端工程师'
  },
  {
    id: '2',
    username: '李四',
    email: 'lisi@example.com',
    age: 32,
    company: '腾讯',
    position: '产品经理'
  },
  {
    id: '3',
    username: '王五',
    email: 'wangwu@example.com',
    age: 45,
    company: '百度',
    position: '技术总监'
  }
])

// 处理用户列表更新
const handleUserUpdate = (updatedUsers: any[]) => {
  users.value = updatedUsers
  console.log('用户列表已更新:', updatedUsers)
}
</script>

<template>
  <h1>{{ msg }}</h1>

  <div class="card">
    <h2>用户列表组件测试</h2>
    
    <h3>可编辑模式：</h3>
    <UserList 
      :users="users" 
      @update="handleUserUpdate"
    />
    
    <h3 style="margin-top: 50px;">只读模式：</h3>
    <UserList 
      :users="users" 
      :read-only="true"
      @update="handleUserUpdate"
    />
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
