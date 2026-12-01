<template>
  <div class="min-h-screen bg-gray-50">
    <!-- Навигационная панель -->
    <nav class="bg-white shadow-sm border-b border-gray-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between h-16">
          <div class="flex items-center">
            <h1 class="text-xl font-bold text-gray-900">Service Desk</h1>
          </div>
          <div class="flex items-center gap-4">
            <div v-if="user" class="flex items-center gap-2">
              <img :src="`https://api.dicebear.com/7.x/initials/svg?seed=${user.name}`" alt="Avatar" class="w-8 h-8 rounded-full border border-gray-200 bg-white">
              <span class="text-sm font-medium text-gray-700">{{ user.name }}</span>
              <span class="bg-gray-100 text-gray-600 text-xs px-2 py-1 rounded">{{ user.role.name }}</span>
            </div>
            <button @click="showProfileModal = true" class="text-gray-500 hover:text-blue-600 text-sm font-medium">Профиль</button>
            <button @click="navigateTo('/stats')" class="text-gray-600 hover:text-blue-600 font-medium mr-4">Статистика</button>
            <button @click="logout" class="text-red-500 hover:text-red-700 text-sm font-medium">Выйти</button>
          </div>
        </div>
      </div>
    </nav>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
      <div class="flex justify-between items-center mb-6">
        <h2 class="text-2xl font-bold text-gray-800">Мои заявки</h2>
        <button @click="showCreateModal = true" class="bg-blue-600 hover:bg-blue-700 text-white font-medium py-2 px-4 rounded-lg shadow transition-colors">
          + Создать заявку
        </button>
      </div>

      <!-- Поиск -->
      <div class="mb-4">
        <input v-model="searchQuery" type="text" placeholder="Поиск по теме..." class="border rounded w-full max-w-md py-2 px-3 shadow-sm focus:ring-blue-500 focus:border-blue-500">
      </div>

      <!-- Загрузка -->
      <div v-if="pending" class="text-center py-10 text-gray-500">
        Загрузка заявок...
      </div>

      <!-- Таблица заявок -->
      <div v-else-if="tickets && tickets.data && tickets.data.length > 0" class="bg-white shadow-md rounded-lg overflow-hidden">
        <table class="min-w-full">
          <thead class="bg-gray-50">
            <tr>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">ID</th>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Тема</th>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Категория</th>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Статус</th>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Приоритет</th>
              <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Дата</th>
              <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">Действия</th>
            </tr>
          </thead>
          <tbody class="bg-white divide-y divide-gray-200">
            <tr v-for="ticket in tickets.data" :key="ticket.id" @click="navigateTo('/tickets/' + ticket.id)" class="hover:bg-gray-50 cursor-pointer">
              <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">#{{ ticket.id }}</td>
              <td class="px-6 py-4 text-sm text-gray-900 font-medium">{{ ticket.title }}</td>
              <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">{{ ticket.category?.name || '—' }}</td>
              <td class="px-6 py-4 whitespace-nowrap">
                <span :class="statusClass(ticket.status)">
                  {{ statusLabel(ticket.status) }}
                </span>
              </td>
              <td class="px-6 py-4 whitespace-nowrap">
                <span :class="{
                  'bg-red-100 text-red-800': ticket.priority === 'high',
                  'bg-yellow-100 text-yellow-800': ticket.priority === 'medium',
                  'bg-green-100 text-green-800': ticket.priority === 'low'
                }" class="px-2 py-1 rounded-full text-xs font-semibold uppercase">
                  {{ ticket.priority }}
                </span>
              </td>
              <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">{{ formatDate(ticket.created_at) }}</td>
              <td class="px-6 py-4 whitespace-nowrap text-right text-sm font-medium">
                <button 
                  v-if="user?.role?.name === 'admin'" 
                  @click.stop="deleteTicket(ticket.id)" 
                  class="text-red-600 hover:text-red-900 font-medium"
                >
                  Удалить
                </button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- Пустое состояние -->
      <div v-else class="text-center py-10 bg-white rounded-lg shadow text-gray-500">
        Заявок не найдено. Создайте первую или измените параметры поиска!
      </div>

      <!-- Пагинация -->
      <div class="mt-4 flex justify-between items-center bg-white p-4 rounded-lg shadow">
        <button 
          @click="changePage(page - 1)" 
          :disabled="page === 1"
          class="bg-gray-100 hover:bg-gray-200 text-gray-700 font-bold py-2 px-4 rounded disabled:opacity-50 disabled:cursor-not-allowed transition-colors"
        >
          Назад
        </button>
        <span class="text-gray-600 text-sm font-medium">Страница {{ page }}</span>
        <button 
          @click="changePage(page + 1)" 
          :disabled="!tickets || tickets.next_page_url === null"
          class="bg-gray-100 hover:bg-gray-200 text-gray-700 font-bold py-2 px-4 rounded disabled:opacity-50 disabled:cursor-not-allowed transition-colors"
        >
          Вперед
        </button>
      </div>

      <!-- Модальное окно создания заявки -->
      <div v-if="showCreateModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
        <div class="bg-white p-6 rounded-lg shadow-xl w-full max-w-lg">
          <h2 class="text-xl font-bold mb-4">Новая заявка</h2>
          
          <form @submit.prevent="createTicket">
            <div class="mb-4">
              <label class="block text-gray-700 text-sm font-bold mb-2">Тема</label>
              <input v-model="newTicket.title" type="text" class="border rounded w-full py-2 px-3" required>
            </div>
            
            <div class="mb-4">
              <label class="block text-gray-700 text-sm font-bold mb-2">Описание</label>
              <textarea v-model="newTicket.description" class="border rounded w-full py-2 px-3" rows="3" required></textarea>
            </div>

            <div class="mb-4">
              <label class="block text-gray-700 text-sm font-bold mb-2">Категория</label>
              <select v-model="newTicket.category_id" class="border rounded w-full py-2 px-3" required>
                <option v-for="cat in categories" :key="cat.id" :value="cat.id">{{ cat.name }}</option>
              </select>
            </div>

            <div class="mb-4">
              <label class="block text-gray-700 text-sm font-bold mb-2">Приоритет</label>
              <select v-model="newTicket.priority" class="border rounded w-full py-2 px-3">
                <option value="low">Низкий</option>
                <option value="medium">Средний</option>
                <option value="high">Высокий</option>
              </select>
            </div>

            <div class="mb-6">
              <label class="block text-gray-700 text-sm font-bold mb-2">Вложение (опционально)</label>
              <input type="file" @change="handleFileUpload" class="block w-full text-sm text-gray-500 file:mr-4 file:py-2 file:px-4 file:rounded file:border-0 file:text-sm file:font-semibold file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100"/>
            </div>

            <div class="flex justify-end gap-2">
              <button type="button" @click="showCreateModal = false" class="text-gray-500 hover:text-gray-700 font-bold py-2 px-4">Отмена</button>
              <button type="submit" class="bg-blue-500 hover:bg-blue-600 text-white font-bold py-2 px-4 rounded">Создать</button>
            </div>
          </form>
        </div>
      </div>

      <!-- Модальное окно профиля -->
      <ProfileModal v-if="showProfileModal" @close="showProfileModal = false" />

    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'

definePageMeta({
  ssr: false
})

const token = ref('')
const user = ref(null)
const categories = ref([])
const showCreateModal = ref(false)
const showProfileModal = ref(false)
const newTicket = ref({
  title: '',
  description: '',
  category_id: 1,
  priority: 'medium'
})
const selectedFile = ref(null)
const tickets = ref(null)
const pending = ref(true)
const searchQuery = ref('')
const page = ref(1)

const fetchTickets = async () => {
  pending.value = true
  try {
    const data = await $fetch('http://127.0.0.1:8000/api/tickets', {
      headers: { Authorization: `Bearer ${token.value}` },
      query: {
        page: page.value,
        search: searchQuery.value
      }
    })
    tickets.value = data
  } catch (err) {
    alert('Ошибка загрузки заявок')
    console.error(err)
  } finally {
    pending.value = false
  }
}

const changePage = (newPage) => {
  if (newPage < 1) return
  page.value = newPage
  fetchTickets()
}

let searchTimeout
watch(searchQuery, () => {
  clearTimeout(searchTimeout)
  searchTimeout = setTimeout(() => {
    page.value = 1
    fetchTickets()
  }, 300)
})

onMounted(async () => {
  token.value = localStorage.getItem('access_token')
  
  if (!token.value) {
    navigateTo('/')
    return
  }

  try {
    const userData = await $fetch('http://127.0.0.1:8000/api/me', {
      headers: { Authorization: `Bearer ${token.value}` }
    })
    user.value = userData
  } catch (err) {
    console.error('Ошибка загрузки профиля:', err)
  }

  try {
    const cats = await $fetch('http://127.0.0.1:8000/api/categories', {
      headers: { Authorization: `Bearer ${token.value}` }
    })
    categories.value = cats
    if (cats.length > 0) {
      newTicket.value.category_id = cats[0].id
    }
  } catch (err) {
    console.error('Ошибка загрузки категорий:', err)
  }

  await fetchTickets()
})

const handleFileUpload = (event) => {
  selectedFile.value = event.target.files[0]
}

const createTicket = async () => {
  if (!newTicket.value.title.trim() || newTicket.value.title.length < 3) {
    return alert('Тема должна быть не менее 3 символов')
  }
  if (!newTicket.value.description.trim() || newTicket.value.description.length < 5) {
    return alert('Описание должно быть не менее 5 символов')
  }

  try {
    const ticket = await $fetch('http://127.0.0.1:8000/api/tickets', {
      method: 'POST',
      headers: {
        Authorization: `Bearer ${token.value}`,
        'Content-Type': 'application/json'
      },
      body: newTicket.value
    })
    
    if (selectedFile.value) {
      const formData = new FormData()
      formData.append('file', selectedFile.value)
      
      await $fetch(`http://127.0.0.1:8000/api/tickets/${ticket.id}/attachments`, {
        method: 'POST',
        headers: { Authorization: `Bearer ${token.value}` },
        body: formData
      })
    }
    
    showCreateModal.value = false
    newTicket.value = { title: '', description: '', category_id: categories.value[0]?.id || 1, priority: 'medium' }
    selectedFile.value = null
    
    page.value = 1
    await fetchTickets()
    alert('Заявка успешно создана!')
    
  } catch (err) {
    alert('Ошибка: ' + (err.data?.message || err.message))
  }
}

const deleteTicket = async (id) => {
  if (!confirm('Вы уверены, что хотите удалить эту заявку?')) return
  
  try {
    await $fetch(`http://127.0.0.1:8000/api/tickets/${id}`, {
      method: 'DELETE',
      headers: { Authorization: `Bearer ${token.value}` }
    })
    
    await fetchTickets()
    alert('Заявка удалена')
  } catch (err) {
    alert('Ошибка удаления: ' + (err.data?.message || err.message))
  }
}

const logout = () => {
  localStorage.removeItem('access_token')
  navigateTo('/')
}

const statusLabel = (status) => {
  const labels = { new: 'Новая', in_progress: 'В работе', resolved: 'Выполнена', closed: 'Закрыта', rejected: 'Отклонена' }
  return labels[status] || status
}

const statusClass = (status) => {
  const classes = {
    new: 'bg-blue-100 text-blue-800 px-2 py-1 rounded-full text-xs font-semibold',
    in_progress: 'bg-yellow-100 text-yellow-800 px-2 py-1 rounded-full text-xs font-semibold',
    resolved: 'bg-green-100 text-green-800 px-2 py-1 rounded-full text-xs font-semibold',
    closed: 'bg-gray-100 text-gray-800 px-2 py-1 rounded-full text-xs font-semibold',
    rejected: 'bg-red-100 text-red-800 px-2 py-1 rounded-full text-xs font-semibold'
  }
  return classes[status] || ''
}

const formatDate = (dateString) => {
  return new Date(dateString).toLocaleDateString('ru-RU', {
    day: '2-digit', month: '2-digit', year: 'numeric',
    hour: '2-digit', minute: '2-digit'
  })
}
</script>