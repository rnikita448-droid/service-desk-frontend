<template>
  <div class="min-h-screen bg-gray-100 p-8">
    <div class="max-w-6xl mx-auto">
      
      <!-- Шапка -->
      <div class="flex justify-between items-center mb-6">
        <h1 class="text-3xl font-bold text-gray-800">Мои заявки</h1>
        <div class="flex gap-4">
          <button @click="showCreateModal = true" class="bg-blue-500 hover:bg-blue-600 text-white font-bold py-2 px-4 rounded shadow">
            + Создать заявку
          </button>
          <button @click="logout" class="text-red-500 hover:text-red-700 font-bold py-2 px-4 rounded border border-red-500">
            Выйти
          </button>
        </div>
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
            </tr>
          </thead>
          <tbody class="bg-white divide-y divide-gray-200">
            <tr v-for="ticket in tickets.data" :key="ticket.id" class="hover:bg-gray-50">
              <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">#{{ ticket.id }}</td>
              <td class="px-6 py-4 text-sm text-gray-900 font-medium">{{ ticket.title }}</td>
              <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">{{ ticket.category?.name || '—' }}</td>
              <td class="px-6 py-4 whitespace-nowrap">
                <span :class="statusClass(ticket.status)">
                  {{ statusLabel(ticket.status) }}
                </span>
              </td>
              <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">{{ ticket.priority }}</td>
              <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500">{{ formatDate(ticket.created_at) }}</td>
            </tr>
          </tbody>
        </table>
      </div>

      <!-- Пустое состояние -->
      <div v-else class="text-center py-10 bg-white rounded-lg shadow text-gray-500">
        У вас пока нет заявок. Создайте первую!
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
                <option value="1">Ремонт ПК</option>
                <option value="2">Настройка ПО</option>
                <option value="3">Доступ к сети</option>
              </select>
            </div>

            <div class="mb-6">
              <label class="block text-gray-700 text-sm font-bold mb-2">Приоритет</label>
              <select v-model="newTicket.priority" class="border rounded w-full py-2 px-3">
                <option value="low">Низкий</option>
                <option value="medium">Средний</option>
                <option value="high">Высокий</option>
              </select>
            </div>

            <div class="flex justify-end gap-2">
              <button type="button" @click="showCreateModal = false" class="text-gray-500 hover:text-gray-700 font-bold py-2 px-4">Отмена</button>
              <button type="submit" class="bg-blue-500 hover:bg-blue-600 text-white font-bold py-2 px-4 rounded">Создать</button>
            </div>
          </form>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

definePageMeta({
  ssr: false
})

const token = ref('')
const showCreateModal = ref(false)
const newTicket = ref({
  title: '',
  description: '',
  category_id: 1,
  priority: 'medium'
})
const tickets = ref(null)
const pending = ref(true)

// Загружаем токен и данные только на клиенте (в браузере)
onMounted(async () => {
  token.value = localStorage.getItem('access_token')
  
  if (!token.value) {
    navigateTo('/')
    return
  }

  try {
    const data = await $fetch('http://127.0.0.1:8000/api/tickets', {
      headers: {
        Authorization: `Bearer ${token.value}`
      }
    })
    tickets.value = data
  } catch (err) {
    console.error('Ошибка загрузки:', err)
  } finally {
    pending.value = false
  }
})

// Создание заявки
const createTicket = async () => {
  try {
    await $fetch('http://127.0.0.1:8000/api/tickets', {
      method: 'POST',
      headers: {
        Authorization: `Bearer ${token.value}`,
        'Content-Type': 'application/json'
      },
      body: newTicket.value
    })
    
    showCreateModal.value = false
    newTicket.value = { title: '', description: '', category_id: 1, priority: 'medium' }
    
    // Перезагружаем данные
    const data = await $fetch('http://127.0.0.1:8000/api/tickets', {
      headers: { Authorization: `Bearer ${token.value}` }
    })
    tickets.value = data
    
  } catch (err) {
    alert('Ошибка при создании заявки: ' + (err.data?.message || err.message))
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