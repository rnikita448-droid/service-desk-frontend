<template>
  <div class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
    <div class="bg-white p-6 rounded-lg shadow-xl w-full max-w-md">
      <h2 class="text-xl font-bold mb-4">Смена пароля</h2>
      
      <form @submit.prevent="changePassword">
        <div class="mb-4">
          <label class="block text-gray-700 text-sm font-bold mb-2">Текущий пароль</label>
          <input v-model="passwords.current" type="password" class="border rounded w-full py-2 px-3" required>
        </div>
        <div class="mb-4">
          <label class="block text-gray-700 text-sm font-bold mb-2">Новый пароль</label>
          <input v-model="passwords.new" type="password" class="border rounded w-full py-2 px-3" required>
        </div>
        <div class="mb-6">
          <label class="block text-gray-700 text-sm font-bold mb-2">Повторите новый пароль</label>
          <input v-model="passwords.confirm" type="password" class="border rounded w-full py-2 px-3" required>
        </div>
        
        <div class="flex justify-end gap-2">
          <button type="button" @click="$emit('close')" class="text-gray-500 hover:text-gray-700 font-bold py-2 px-4">Отмена</button>
          <button type="submit" class="bg-blue-500 hover:bg-blue-600 text-white font-bold py-2 px-4 rounded">Сохранить</button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useToast } from 'vue-toastification'

const emit = defineEmits(['close'])
const toast = useToast()

const passwords = ref({ current: '', new: '', confirm: '' })

const changePassword = async () => {
  const token = localStorage.getItem('access_token')
  
  if (passwords.value.new !== passwords.value.confirm) {
    return toast.error('Новые пароли не совпадают!')
  }

  try {
    await $fetch('http://127.0.0.1:8000/api/user/password', {
      method: 'PATCH',
      headers: { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' },
      body: {
        current_password: passwords.value.current,
        new_password: passwords.value.new,
        new_password_confirmation: passwords.value.confirm
      }
    })
    toast.success('Пароль успешно изменен!')
    emit('close')
  } catch (err) {
    toast.error(err.data?.message || 'Ошибка смены пароля')
  }
}
</script>