<script setup lang="ts">
import { ref, onMounted } from 'vue'
import axios from 'axios'
import UserList from './user-list/index.vue'

defineProps<{ msg: string }>()

// 用户数据类型定义
const users = ref<{
  id: string
  username: string
  email: string
  age: number
  company: string
  position: string
}[]>([])

// 获取用户数据
const fetchUsers = async () => {
    const response = await axios.get('/api/user.json')
    users.value = response.data;
}

// 处理用户列表更新
const handleUserUpdate = (updatedUsers: any[]) => {
  users.value = updatedUsers
  console.log('用户列表已更新:', updatedUsers)
}

// 组件挂载时获取数据
onMounted(() => {
  fetchUsers()
})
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
