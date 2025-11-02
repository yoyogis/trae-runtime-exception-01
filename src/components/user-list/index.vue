<template>
  <div class="user-list-container">
    <div class="header-actions">
      <!-- 过滤表单 -->
      <el-form :inline="true" class="filter-form">
        <el-form-item label="姓名">
          <el-input
            v-model="filters.username"
            placeholder="请输入姓名"
            clearable
            @clear="handleFilter"
            @input="handleFilter"
          />
        </el-form-item>
        <el-form-item label="工作单位">
          <el-input
            v-model="filters.company"
            placeholder="请输入工作单位"
            clearable
            @clear="handleFilter"
            @input="handleFilter"
          />
        </el-form-item>
        <el-form-item label="年龄区间">
          <el-input-number
            v-model="filters.ageRange[0]"
            :min="0"
            :max="filters.ageRange[1]"
            placeholder="最小年龄"
            @change="handleFilter"
          />
          <span class="age-separator">-</span>
          <el-input-number
            v-model="filters.ageRange[1]"
            :min="filters.ageRange[0]"
            :max="150"
            placeholder="最大年龄"
            @change="handleFilter"
          />
        </el-form-item>
      </el-form>

      <!-- 添加按钮（非只读模式显示） -->
      <el-button 
        v-if="!readOnly" 
        type="primary" 
        @click="showAddDialog = true"
        class="add-user-btn"
      >
        添加用户
      </el-button>
    </div>

    <!-- 表格显示用户列表 -->
    <el-table
      v-loading="loading"
      :data="paginatedUsers"
      style="width: 100%"
      @sort-change="handleSortChange"
    >
      <!-- 头像列 -->
      <el-table-column prop="avatar" label="头像" width="100">
        <template #default="{ row }">
          <el-avatar
            :src="row.avatar || undefined"
            class="avatar"
          >
            <el-icon v-if="!row.avatar"><User /></el-icon>
          </el-avatar>
        </template>
      </el-table-column>

      <!-- 用户名列 -->
      <el-table-column prop="username" label="用户名" width="180"></el-table-column>

      <!-- 邮箱列 -->
      <el-table-column prop="email" label="邮箱" width="200"></el-table-column>

      <!-- 年龄列 -->
      <el-table-column prop="age" label="年龄" width="100"></el-table-column>

      <!-- 工作单位列（可排序） -->
      <el-table-column prop="company" label="工作单位" width="180" sortable="custom"></el-table-column>

      <!-- 职位列 -->
      <el-table-column prop="position" label="职位" width="180"></el-table-column>

      <!-- 操作列 -->
      <el-table-column label="操作" width="180" fixed="right">
        <template #default="{ row }">
          <!-- 只读模式显示详情按钮 -->
          <el-button 
            v-if="readOnly" 
            type="info" 
            size="small"
            @click="showDetail(row)"
          >
            详情
          </el-button>
          <!-- 非只读模式显示编辑和删除按钮 -->
          <template v-else>
            <el-button 
              type="primary" 
              size="small"
              @click="editUser(row)"
            >
              编辑
            </el-button>
            <el-button 
              type="danger" 
              size="small"
              @click="deleteUser(row)"
            >
              删除
            </el-button>
          </template>
        </template>
      </el-table-column>
    </el-table>

    <!-- 空状态提示 -->
    <div v-if="!loading && users.length === 0" class="empty-state">
      <el-empty description="暂无用户，点击按钮添加用户" />
    </div>

    <!-- 分页组件 -->
    <div v-if="users.length > 0" class="pagination">
      <el-pagination
        v-model:current-page="currentPage"
        :page-size="pageSize"
        layout="prev, pager, next"
        :total="users.length"
        @current-change="handleCurrentChange"
      />
    </div>

    <!-- 添加用户对话框 -->
    <el-dialog
      v-model="showAddDialog"
      title="添加用户"
      width="600px"
      @close="resetForm('addForm')"
    >
      <el-form
        ref="addFormRef"
        :model="addForm"
        :rules="rules"
        label-width="80px"
      >
        <el-form-item label="用户名" prop="username">
          <el-input v-model="addForm.username" placeholder="请输入用户名" />
        </el-form-item>
        <el-form-item label="头像">
          <el-upload
            v-model:file-list="avatarFileList"
            class="avatar-uploader"
            :show-file-list="false"
            :on-success="handleAvatarSuccess"
            :before-upload="beforeAvatarUpload"
            action=""
            accept="image/*"
          >
            <img v-if="addForm.avatar" :src="addForm.avatar" class="avatar-preview" />
            <el-icon v-else class="avatar-uploader-icon"><Plus /></el-icon>
          </el-upload>
        </el-form-item>
        <el-form-item label="邮箱" prop="email">
          <el-input v-model="addForm.email" type="email" placeholder="请输入邮箱" />
        </el-form-item>
        <el-form-item label="年龄" prop="age">
          <el-input-number v-model="addForm.age" :min="1" :max="150" />
        </el-form-item>
        <el-form-item label="工作单位" prop="company">
          <el-input v-model="addForm.company" placeholder="请输入工作单位" />
        </el-form-item>
        <el-form-item label="职位" prop="position">
          <el-input v-model="addForm.position" placeholder="请输入职位" />
        </el-form-item>
      </el-form>
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="showAddDialog = false">取消</el-button>
          <el-button type="primary" @click="confirmAdd">确认</el-button>
        </span>
      </template>
    </el-dialog>

    <!-- 编辑用户对话框 -->
    <el-dialog
      v-model="showEditDialog"
      title="编辑用户"
      width="600px"
      @close="resetForm('editForm')"
    >
      <el-form
        ref="editFormRef"
        :model="editForm"
        :rules="rules"
        label-width="80px"
      >
        <el-form-item label="用户名" prop="username">
          <el-input v-model="editForm.username" placeholder="请输入用户名" />
        </el-form-item>
        <el-form-item label="头像">
          <el-upload
            v-model:file-list="editAvatarFileList"
            class="avatar-uploader"
            :show-file-list="false"
            :on-success="handleEditAvatarSuccess"
            :before-upload="beforeAvatarUpload"
            action=""
            accept="image/*"
          >
            <img v-if="editForm.avatar" :src="editForm.avatar" class="avatar-preview" />
            <el-icon v-else class="avatar-uploader-icon"><Plus /></el-icon>
          </el-upload>
        </el-form-item>
        <el-form-item label="邮箱" prop="email">
          <el-input v-model="editForm.email" type="email" placeholder="请输入邮箱" />
        </el-form-item>
        <el-form-item label="年龄" prop="age">
          <el-input-number v-model="editForm.age" :min="1" :max="150" />
        </el-form-item>
        <el-form-item label="工作单位" prop="company">
          <el-input v-model="editForm.company" placeholder="请输入工作单位" />
        </el-form-item>
        <el-form-item label="职位" prop="position">
          <el-input v-model="editForm.position" placeholder="请输入职位" />
        </el-form-item>
      </el-form>
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="showEditDialog = false">取消</el-button>
          <el-button type="primary" @click="confirmEdit">确认</el-button>
        </span>
      </template>
    </el-dialog>

    <!-- 删除确认对话框 -->
    <el-dialog
      v-model="showDeleteDialog"
      title="删除确认"
      width="30%"
      :before-close="handleDeleteClose"
    >
      <span>确定要删除用户 {{ deleteUserName }} 吗？</span>
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="showDeleteDialog = false">取消</el-button>
          <el-button type="danger" @click="confirmDelete">确定</el-button>
        </span>
      </template>
    </el-dialog>

    <!-- 详情对话框 -->
    <el-dialog
      v-model="showDetailDialog"
      title="用户详情"
      width="40%"
    >
      <div class="detail-info">
        <div class="detail-item">
          <span class="detail-label">用户名：</span>
          <span>{{ detailUser.username }}</span>
        </div>
        <div class="detail-item">
          <span class="detail-label">头像：</span>
          <el-avatar
            :src="detailUser.avatar || undefined"
            class="detail-avatar"
          >
            <el-icon v-if="!detailUser.avatar"><User /></el-icon>
          </el-avatar>
        </div>
        <div class="detail-item">
          <span class="detail-label">邮箱：</span>
          <span>{{ detailUser.email }}</span>
        </div>
        <div class="detail-item">
          <span class="detail-label">年龄：</span>
          <span>{{ detailUser.age }}</span>
        </div>
        <div class="detail-item">
          <span class="detail-label">工作单位：</span>
          <span>{{ detailUser.company }}</span>
        </div>
        <div class="detail-item">
          <span class="detail-label">职位：</span>
          <span>{{ detailUser.position }}</span>
        </div>
      </div>
      <template #footer>
        <span class="dialog-footer">
          <el-button @click="showDetailDialog = false">关闭</el-button>
        </span>
      </template>
    </el-dialog>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch, nextTick } from 'vue'
import { User, Plus } from '@element-plus/icons-vue'
import { ElMessage } from 'element-plus'
import type { UploadFile, UploadProps } from 'element-plus'

// 定义用户类型
interface User {
  id: string
  username: string
  avatar?: string
  email: string
  age: number
  company: string
  position: string
}

// 定义属性
const props = defineProps<{
  users?: User[]
  readOnly?: boolean
}>()

// 定义事件
const emit = defineEmits<{
  'update': [users: User[]]
}>()

// 响应式数据
const loading = ref(false)
const originUsers = ref<User[]>(props.users || [])
const currentPage = ref(1)
const pageSize = ref(10)
const showAddDialog = ref(false)
const showEditDialog = ref(false)
const showDeleteDialog = ref(false)
const showDetailDialog = ref(false)
const deleteUserId = ref()
const deleteUserName = ref('')
const editUserId = ref('')
const sortField = ref('')
const sortOrder = ref<'ascending' | 'descending'>('ascending')
const addForm = ref<Partial<User>>({
  username: '',
  email: '',
  age: 18,
  company: '',
  position: ''
})
const editForm = ref<Partial<User>>({
  username: '',
  email: '',
  age: 18,
  company: '',
  position: ''
})
const detailUser = ref<Partial<User>>({})
const avatarFileList = ref<UploadFile[]>([])
const editAvatarFileList = ref<UploadFile[]>([])

// 过滤相关的响应式数据
const filters = ref({
  username: '',
  company: '',
  ageRange: [0, 150]
})

// 处理过滤方法
const handleFilter = () => {
  // 确保最小年龄不大于最大年龄
  if (filters.value.ageRange[0] > filters.value.ageRange[1]) {
    [filters.value.ageRange[0], filters.value.ageRange[1]] = [filters.value.ageRange[1], filters.value.ageRange[0]]
  }
  // 重置分页到第一页
  currentPage.value = 1
}

// 表单验证规则
const rules = {
  username: [
    { required: true, message: '请输入用户名', trigger: 'blur' },
    { min: 2, max: 20, message: '长度在 2 到 20 个字符', trigger: 'blur' }
  ],
  email: [
    { required: true, message: '请输入邮箱', trigger: 'blur' },
    { type: 'email', message: '请输入正确的邮箱格式', trigger: 'blur' }
  ],
  age: [
    { required: true, message: '请输入年龄', trigger: 'change' }
  ],
  company: [
    { required: true, message: '请输入工作单位', trigger: 'blur' }
  ],
  position: [
    { required: true, message: '请输入职位', trigger: 'blur' }
  ]
}

// 表单引用
const addFormRef = ref()
const editFormRef = ref()

// 监听外部传入的用户列表变化
watch(() => props.users, (newUsers) => {
  if (newUsers) {
    originUsers.value = newUsers
  }
}, { deep: true })

// 计算排序后的用户列表
const sortedUsers = computed(() => {
  if (!sortField.value) {
    return originUsers.value
  }
  const sorted = [...originUsers.value].sort((a, b) => {
    const aVal = a[sortField.value as keyof User]
    const bVal = b[sortField.value as keyof User]
    if (typeof aVal === 'string' && typeof bVal === 'string') {
      return sortOrder.value === 'ascending' ? aVal.localeCompare(bVal) : bVal.localeCompare(aVal)
    }
    return 0
  })
  return sorted
})

// 计算过滤后的用户列表
const users = computed(() => {
  return sortedUsers.value.filter(user => {
    // 姓名过滤
    if (filters.value.username && !user.username.toLowerCase().includes(filters.value.username.toLowerCase())) {
      return false
    }
    // 工作单位过滤
    if (filters.value.company && !user.company.toLowerCase().includes(filters.value.company.toLowerCase())) {
      return false
    }
    // 年龄区间过滤
    if (user.age < filters.value.ageRange[0] || user.age > filters.value.ageRange[1]) {
      return false
    }
    return true
  })
})

// 计算分页后的用户列表
const paginatedUsers = computed(() => {
  const start = (currentPage.value - 1) * pageSize.value
  const end = start + pageSize.value
  return users.value.slice(start, end)
})

// 处理排序变化
const handleSortChange = ({ prop, order }: any) => {
  if (prop === 'company') {
    sortField.value = prop
    sortOrder.value = order === 'ascending' ? 'ascending' : 'descending'
  }
}

// 处理分页变化
const handleCurrentChange = (val: number) => {
  currentPage.value = val
}

// 生成唯一ID
const generateId = () => {
  return Date.now().toString(36) + Math.random().toString(36).substr(2)
}

// 重置表单
const resetForm = (formName: string) => {
  nextTick(() => {
    if (formName === 'addForm' && addFormRef.value) {
      addFormRef.value.resetFields()
      addForm.value = {
        username: '',
        email: '',
        age: 18,
        company: '',
        position: ''
      }
      avatarFileList.value = []
    } else if (formName === 'editForm' && editFormRef.value) {
      editFormRef.value.resetFields()
      editAvatarFileList.value = []
    }
  })
}

// 头像上传前检查
const beforeAvatarUpload: UploadProps['beforeUpload'] = (rawFile) => {
  if (rawFile.type.indexOf('image/') === -1) {
    ElMessage.error('只能上传图片文件！')
    return false
  }
  const maxSize = 1024 * 1024 * 2 // 2MB
  if (rawFile.size > maxSize) {
    ElMessage.error('上传头像图片大小不能超过 2MB！')
    return false
  }
  return true
}

// 添加头像上传成功处理
const handleAvatarSuccess = (_res: any, file: UploadFile) => {
  // 在实际项目中，这里应该上传到服务器并获取URL
  // 这里使用本地URL模拟
  const reader = new FileReader()
  reader.onload = (e) => {
    addForm.value.avatar = e.target?.result as string
  }
  reader.readAsDataURL(file.raw as File)
}

// 编辑头像上传成功处理
const handleEditAvatarSuccess = (_res: any, file: UploadFile) => {
  const reader = new FileReader()
  reader.onload = (e) => {
    editForm.value.avatar = e.target?.result as string
  }
  reader.readAsDataURL(file.raw as File)
}

// 确认添加用户
const confirmAdd = async () => {
  if (!addFormRef.value) return
  try {
    await addFormRef.value.validate()
    const newUser: User = {
      id: generateId(),
      username: addForm.value.username!,
      avatar: addForm.value.avatar,
      email: addForm.value.email!,
      age: addForm.value.age!,
      company: addForm.value.company!,
      position: addForm.value.position!
    }
    originUsers.value.push(newUser)
    showAddDialog.value = false
    emitUpdate()
    ElMessage.success('添加成功')
  } catch (error) {
    console.error('表单验证失败', error)
  }
}

// 编辑用户
const editUser = (user?: any) => {
  editUserId.value = user.id
  editForm.value = { ...user }
  // 初始化头像文件列表
  if (user.avatar) {
    editAvatarFileList.value = [{ url: user.avatar }]
  } else {
    editAvatarFileList.value = []
  }
  showEditDialog.value = true
}

// 确认编辑用户
const confirmEdit = async () => {
  if (!editFormRef.value) return
  try {
    await editFormRef.value.validate()
    const index = originUsers.value.findIndex(u => u.id === editUserId.value)
    if (index !== -1) {
      originUsers.value[index] = {
        ...originUsers.value[index],
        ...editForm.value
      } as User
      showEditDialog.value = false
      emitUpdate()
      ElMessage.success('编辑成功')
    }
  } catch (error) {
    console.error('表单验证失败', error)
  }
}

// 删除用户
const deleteUser = (user?: any) => {
  deleteUserId.value = user.id
  deleteUserName.value = user.username || ''
  showDeleteDialog.value = true
}

// 处理删除对话框关闭
const handleDeleteClose = () => {
  deleteUserId.value = ''
  deleteUserName.value = ''
}

// 确认删除用户
const confirmDelete = () => {
  const index = originUsers.value.findIndex(u => u.id === deleteUserId.value)
  if (index !== -1) {
    originUsers.value.splice(index, 1)
    showDeleteDialog.value = false
    // 重置分页
    const totalPages = Math.ceil(users.value.length / pageSize.value)
    if (currentPage.value > totalPages) {
      currentPage.value = totalPages || 1
    }
    emitUpdate()
    ElMessage.success('删除成功')
  }
}

// 显示用户详情
const showDetail = (user?: any) => {
  detailUser.value = user
  showDetailDialog.value = true
}

// 触发更新事件
const emitUpdate = () => {
  emit('update', [...originUsers.value])
}
</script>

<style scoped>
.user-list-container {
  padding: 20px;
}

.header-actions {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 20px;
}

.filter-form {
  flex: 1;
  margin-right: 20px;
}

.age-separator {
  margin: 0 8px;
}

.add-user-btn {
  flex-shrink: 0;
}

.avatar {
  width: 40px;
  height: 40px;
}

.avatar-uploader {
  width: 100px;
  height: 100px;
}

.avatar-preview {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  object-fit: cover;
}

.avatar-uploader-icon {
  font-size: 24px;
}

.pagination {
  margin-top: 20px;
  text-align: right;
}

.empty-state {
  margin-top: 50px;
}

.detail-info {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.detail-item {
  display: flex;
  align-items: center;
  gap: 8px;
}

.detail-label {
  width: 80px;
  font-weight: 500;
}

.detail-avatar {
  width: 60px;
  height: 60px;
}
</style>