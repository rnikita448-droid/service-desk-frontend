<template>
  <div class="min-h-screen flex items-center justify-center bg-gray-100">
    <div class="bg-white p-8 rounded-lg shadow-md w-full max-w-md">
      <h1 class="text-2xl font-bold mb-6 text-center">Вход в Service Desk</h1>
      
      <form @submit.prevent="login">
        <div class="mb-4">
          <label class="block text-gray-700 text-sm font-bold mb-2">Email</label>
          <input v-model="email" type="email" class="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700 leading-tight focus:outline-none focus:shadow-outline" required>
        </div>
        
        <div class="mb-6">
          <label class="block text-gray-700 text-sm font-bold mb-2">Пароль</label>
          <input v-model="password" type="password" class="shadow appearance-none border rounded w-full py-2 px-3 text-gray-700 mb-3 leading-tight focus:outline-none focus:shadow-outline" required>
        </div>
        
        <div v-if="error" class="mb-4 text-red-500 text-sm">{{ error }}</div>
        
        <button type="submit" class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded focus:outline-none focus:shadow-outline w-full">
          Войти
        </button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Отключаем SSR для этой страницы
definePageMeta({
  ssr: false
})

const email = ref('test@example.com')
const password = ref('password123')
const error = ref('')

const login = async () => {
  error.value = ''
  try {
    const response = await $fetch('http://127.0.0.1:8000/oauth/token', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/x-www-form-urlencoded'
      },
      body: new URLSearchParams({
        grant_type: 'password',
        client_id: '01a1e53f-e336-7ba1-8617-34be3aba36c6',
        client_secret: '1cit4FDjZxhYibCroAMo3DKQ97IQnNO7KPtLITSl',
        username: email.value,
        password: password.value,
        scope: ''
      })
    })
    
    localStorage.setItem('access_token', response.access_token)
    
    // Переходим на страницу заявок
    await navigateTo('/tickets')
    
  } catch (err) {
    error.value = err.data?.message || err.message || 'Ошибка авторизации'
    console.error('Ошибка:', err)
  }
}
</script>