<script setup lang="ts">
import { ref, onMounted } from 'vue'
import UserList from './components/user-list/index.vue'
import type { User } from './components/user-list/index.vue'

const users = ref<User[]>([])
const loading = ref(true)

// 请求用户数据
onMounted(async () => {
  try {
    const response = await fetch('/api/users.json')
    if (!response.ok) {
      throw new Error('网络请求失败')
    }
    const data = await response.json()
    console.log('请求到的用户数据:', data)
    users.value = data
    console.log('users.value:', users.value)
  } catch (error) {
    console.error('请求用户数据失败:', error)
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <div style="max-width: 1200px; margin: 0 auto; padding: 20px;">
    <h1 style="text-align: center; margin-bottom: 40px;">用户管理系统</h1>
    
    <!-- 编辑模式用户列表 -->
    <div style="margin-bottom: 60px;">
      <h2 style="margin-bottom: 20px;">编辑模式</h2>
      <UserList v-if="!loading" :users="users" @update="(newUsers) => users.value = newUsers" />
      <el-skeleton v-else :rows="10" animated />
    </div>
    
    <!-- 只读模式用户列表 -->
    <div>
      <h2 style="margin-bottom: 20px;">只读模式</h2>
      <UserList v-if="!loading" :users="users" read-only />
      <el-skeleton v-else :rows="10" animated />
    </div>
  </div>
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
