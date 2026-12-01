<template>
  <div class="min-h-screen bg-gray-50 p-8">
    <div class="max-w-4xl mx-auto">
      <button @click="navigateTo('/tickets')" class="text-blue-600 hover:underline mb-4 flex items-center font-medium">
        ← Назад к списку
      </button>

      <div v-if="pending" class="text-center py-10 text-gray-500">
        Загрузка...
      </div>

      <div v-else-if="ticket" class="space-y-6">
        <!-- Карточка заявки -->
        <div class="bg-white p-6 rounded-lg shadow-sm border border-gray-200">
          <div class="flex justify-between items-start mb-4">
            <div>
              <h1 class="text-2xl font-bold text-gray-900">{{ ticket.title }}</h1>
              <p class="text-sm text-gray-500 mt-1">Заявка #{{ ticket.id }} от {{ formatDate(ticket.created_at) }}</p>
            </div>
            <div class="flex gap-2">
              <span :class="statusClass(ticket.status)">{{ statusLabel(ticket.status) }}</span>
              <span class="bg-gray-100 text-gray-800 px-2 py-1 rounded-full text-xs font-semibold">{{ ticket.priority }}</span>
            </div>
          </div>
          
          <div class="border-t border-gray-200 pt-4">
            <p class="text-gray-700 whitespace-pre-wrap">{{ ticket.description }}</p>
          </div>

          <!-- Кнопки смены статуса (с проверкой ролей) -->
          <div class="mt-6 flex gap-2 border-t border-gray-100 pt-4">
            <!-- Исполнитель берет в работу -->
            <button v-if="ticket.status === 'new' && user?.role?.name === 'executor'" @click="changeStatus('in_progress')" class="bg-yellow-500 hover:bg-yellow-600 text-white font-bold py-2 px-4 rounded shadow">
              Взять в работу
            </button>
            
            <!-- Исполнитель отмечает выполненной -->
            <button v-if="ticket.status === 'in_progress' && user?.role?.name === 'executor'" @click="changeStatus('resolved')" class="bg-green-500 hover:bg-green-600 text-white font-bold py-2 px-4 rounded shadow">
              Отметить выполненной
            </button>

            <!-- Заявитель (автор заявки) закрывает -->
            <button v-if="ticket.status === 'resolved' && ticket.user_id === user?.id" @click="changeStatus('closed')" class="bg-gray-600 hover:bg-gray-700 text-white font-bold py-2 px-4 rounded shadow">
              Закрыть заявку
            </button>
          </div>
        </div>

        <!-- Вложения -->
        <div v-if="ticket.attachments && ticket.attachments.length > 0" class="bg-white p-6 rounded-lg shadow-sm border border-gray-200">
          <h3 class="text-lg font-bold mb-3 text-gray-800">Вложения</h3>
          <ul class="space-y-2">
            <li v-for="file in ticket.attachments" :key="file.id">
              <a :href="'http://127.0.0.1:8000/storage/' + file.file_path" target="_blank" class="text-blue-600 hover:underline flex items-center gap-2">
                📎 {{ file.file_name }}
              </a>
            </li>
          </ul>
        </div>

        <!-- Комментарии -->
        <div class="bg-white p-6 rounded-lg shadow-sm border border-gray-200">
          <h3 class="text-lg font-bold mb-4 text-gray-800">Комментарии</h3>
          
          <div v-if="ticket.comments && ticket.comments.length > 0" class="space-y-4 mb-6">
            <div v-for="comment in ticket.comments" :key="comment.id" class="bg-gray-50 p-3 rounded-lg border border-gray-100">
              <div class="flex justify-between text-xs text-gray-500 mb-2">
                <span class="font-bold text-gray-700">{{ comment.user?.name || 'Пользователь' }}</span>
                <span>{{ formatDate(comment.created_at) }}</span>
              </div>
              <p class="text-gray-800 text-sm">{{ comment.text }}</p>
            </div>
          </div>
          <p v-else class="text-gray-500 text-sm mb-4">Комментариев пока нет. Будьте первым!</p>

          <!-- Форма добавления -->
          <form @submit.prevent="addComment" class="flex gap-2">
            <input v-model="newComment" type="text" placeholder="Написать комментарий..." class="flex-1 border border-gray-300 rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-500 focus:border-blue-500" required>
            <button type="submit" class="bg-blue-600 hover:bg-blue-700 text-white px-5 py-2 rounded-lg font-medium shadow transition-colors">Отправить</button>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'

definePageMeta({ ssr: false })

const route = useRoute()
const id = route.params.id
const token = ref('')
const user = ref(null) // Добавили переменную для пользователя
const ticket = ref(null)
const pending = ref(true)
const newComment = ref('')

onMounted(async () => {
  token.value = localStorage.getItem('access_token')
  if (!token.value) return navigateTo('/')
  
  // Загружаем профиль текущего пользователя (чтобы знать его роль)
  try {
    const userData = await $fetch('http://127.0.0.1:8000/api/me', {
      headers: { Authorization: `Bearer ${token.value}` }
    })
    user.value = userData
  } catch (err) {
    console.error('Ошибка загрузки профиля:', err)
  }

  await fetchTicket()
})

const fetchTicket = async () => {
  pending.value = true
  try {
    const data = await $fetch(`http://127.0.0.1:8000/api/tickets/${id}`, {
      headers: { Authorization: `Bearer ${token.value}` }
    })
    ticket.value = data
  } catch (err) {
    console.error(err)
    alert('Ошибка загрузки заявки. Возможно, у вас нет прав.')
    navigateTo('/tickets')
  } finally {
    pending.value = false
  }
}

const changeStatus = async (newStatus) => {
  try {
    await $fetch(`http://127.0.0.1:8000/api/tickets/${id}/status`, {
      method: 'PATCH',
      headers: { 
        Authorization: `Bearer ${token.value}`,
        'Content-Type': 'application/json'
      },
      body: { status: newStatus }
    })
    await fetchTicket()
  } catch (err) {
    alert('Ошибка смены статуса: ' + (err.data?.message || err.message))
  }
}

const addComment = async () => {
  if (!newComment.value.trim()) return
  try {
    await $fetch(`http://127.0.0.1:8000/api/tickets/${id}/comments`, {
      method: 'POST',
      headers: { 
        Authorization: `Bearer ${token.value}`,
        'Content-Type': 'application/json'
      },
      body: { text: newComment.value }
    })
    newComment.value = ''
    await fetchTicket()
  } catch (err) {
    alert('Ошибка добавления комментария: ' + (err.data?.message || err.message))
  }
}

const statusLabel = (status) => {
  const labels = { new: 'Новая', in_progress: 'В работе', resolved: 'Выполнена', closed: 'Закрыта', rejected: 'Отклонена' }
  return labels[status] || status
}

const statusClass = (status) => {
  const classes = {
    new: 'bg-blue-100 text-blue-800 px-3 py-1 rounded-full text-xs font-semibold',
    in_progress: 'bg-yellow-100 text-yellow-800 px-3 py-1 rounded-full text-xs font-semibold',
    resolved: 'bg-green-100 text-green-800 px-3 py-1 rounded-full text-xs font-semibold',
    closed: 'bg-gray-100 text-gray-800 px-3 py-1 rounded-full text-xs font-semibold',
    rejected: 'bg-red-100 text-red-800 px-3 py-1 rounded-full text-xs font-semibold'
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