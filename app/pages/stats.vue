<template>
  <div class="min-h-screen bg-gray-50 p-8">
    <div class="max-w-4xl mx-auto">
      
      <!-- Шапка -->
      <div class="flex justify-between items-center mb-8">
        <h1 class="text-3xl font-bold text-gray-800">Статистика</h1>
        <div class="flex gap-4">
          <button v-if="user?.role?.name === 'admin'" @click="showCategoryModal = true" class="bg-indigo-600 hover:bg-indigo-700 text-white font-medium py-2 px-4 rounded-lg shadow transition-colors">
            Управление категориями
          </button>
          <button @click="navigateTo('/tickets')" class="text-blue-600 hover:underline font-medium self-center">← К заявкам</button>
        </div>
      </div>

      <!-- Загрузка -->
      <div v-if="pending" class="text-center py-10 text-gray-500">
        Загрузка данных...
      </div>

      <!-- Карточки статистики -->
      <div v-else-if="stats" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
        <!-- Всего -->
        <div class="bg-white p-6 rounded-lg shadow border-l-4 border-blue-500">
          <p class="text-gray-500 text-sm font-medium uppercase tracking-wider">Всего заявок</p>
          <p class="text-3xl font-bold text-gray-900 mt-2">{{ stats.total }}</p>
        </div>

        <!-- Новые -->
        <div class="bg-white p-6 rounded-lg shadow border-l-4 border-yellow-500">
          <p class="text-gray-500 text-sm font-medium uppercase tracking-wider">Новые</p>
          <p class="text-3xl font-bold text-gray-900 mt-2">{{ stats.new }}</p>
        </div>

        <!-- В работе -->
        <div class="bg-white p-6 rounded-lg shadow border-l-4 border-indigo-500">
          <p class="text-gray-500 text-sm font-medium uppercase tracking-wider">В работе</p>
          <p class="text-3xl font-bold text-gray-900 mt-2">{{ stats.in_progress }}</p>
        </div>

        <!-- Выполнено -->
        <div class="bg-white p-6 rounded-lg shadow border-l-4 border-green-500">
          <p class="text-gray-500 text-sm font-medium uppercase tracking-wider">Выполнено</p>
          <p class="text-3xl font-bold text-gray-900 mt-2">{{ stats.resolved }}</p>
        </div>
      </div>

      <!-- Модальное окно управления категориями -->
      <div v-if="showCategoryModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
        <div class="bg-white p-6 rounded-lg shadow-xl w-full max-w-lg">
          <h2 class="text-xl font-bold mb-4">Управление категориями</h2>
          
          <!-- Список существующих категорий -->
          <div class="mb-6 max-h-60 overflow-y-auto border border-gray-100 rounded-lg">
            <ul class="divide-y divide-gray-100">
              <li v-for="cat in categories" :key="cat.id" class="py-3 px-4 flex justify-between items-center hover:bg-gray-50">
                <span class="text-gray-800 font-medium">{{ cat.name }}</span>
              </li>
              <li v-if="categories.length === 0" class="py-3 px-4 text-gray-500 text-sm text-center">
                Категорий пока нет
              </li>
            </ul>
          </div>

          <!-- Форма добавления -->
          <form @submit.prevent="createCategory" class="flex gap-2">
            <input v-model="newCategoryName" type="text" placeholder="Название новой категории..." class="flex-1 border rounded px-3 py-2 focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500" required>
            <button type="submit" class="bg-indigo-600 hover:bg-indigo-700 text-white px-4 py-2 rounded font-medium transition-colors">Добавить</button>
          </form>

          <div class="mt-4 flex justify-end">
            <button type="button" @click="showCategoryModal = false" class="text-gray-500 hover:text-gray-700 font-bold py-2 px-4">Закрыть</button>
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

definePageMeta({ ssr: false })

const stats = ref(null)
const pending = ref(true)

// Переменные для работы с категориями
const user = ref(null)
const categories = ref([])
const showCategoryModal = ref(false)
const newCategoryName = ref('')

onMounted(async () => {
  const token = localStorage.getItem('access_token')
  if (!token) return navigateTo('/')

  // 1. Загружаем пользователя (чтобы узнать роль)
  try {
    const userData = await $fetch('http://127.0.0.1:8000/api/me', {
      headers: { Authorization: `Bearer ${token}` }
    })
    user.value = userData
  } catch (err) {
    console.error('Ошибка загрузки профиля:', err)
  }

  // 2. Загружаем статистику
  try {
    stats.value = await $fetch('http://127.0.0.1:8000/api/stats', {
      headers: { Authorization: `Bearer ${token}` }
    })
  } catch (err) {
    console.error('Ошибка статистики:', err)
  }

  // 3. Загружаем категории
  await fetchCategories()

  pending.value = false
})

const fetchCategories = async () => {
  const token = localStorage.getItem('access_token')
  try {
    categories.value = await $fetch('http://127.0.0.1:8000/api/categories', {
      headers: { Authorization: `Bearer ${token}` }
    })
  } catch (err) {
    console.error('Ошибка загрузки категорий:', err)
  }
}

const createCategory = async () => {
  if (!newCategoryName.value.trim()) return
  const token = localStorage.getItem('access_token')
  
  try {
    await $fetch('http://127.0.0.1:8000/api/categories', {
      method: 'POST',
      headers: { 
        Authorization: `Bearer ${token}`,
        'Content-Type': 'application/json'
      },
      body: { name: newCategoryName.value }
    })
    
    newCategoryName.value = ''
    await fetchCategories() // Обновляем список
    alert('Категория успешно добавлена!')
  } catch (err) {
    alert('Ошибка создания категории: ' + (err.data?.message || err.message))
  }
}
</script>