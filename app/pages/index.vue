<template>
  <div class="min-h-screen flex items-center justify-center bg-gray-100">
    <div class="bg-white p-8 rounded-lg shadow-lg w-full max-w-md">
      <h1 class="text-2xl font-bold mb-6 text-center">
        {{ isLogin ? "Login" : "Register" }}
      </h1>

      <form @submit.prevent="submitForm" class="space-y-4">
        <!-- Username solo para registro -->
        <div v-if="!isLogin">
          <label class="block text-gray-700">Username</label>
          <input v-model="username" type="text" required class="w-full p-2 border rounded" />
        </div>

        <div>
          <label class="block text-gray-700">Email</label>
          <input v-model="email" type="email" required class="w-full p-2 border rounded" />
        </div>

        <div>
          <label class="block text-gray-700">Password</label>
          <input v-model="password" type="password" required class="w-full p-2 border rounded" />
        </div>

        <button type="submit" class="w-full bg-blue-600 text-white p-2 rounded hover:bg-blue-700 cursor-pointer">
          {{ isLogin ? "Login" : "Register" }}
        </button>
      </form>

      <p class="text-center text-gray-500 text-sm mt-4">
        <span v-if="!isLogin">¿Ya te has registrado? 
          <button @click="toggleForm" class="text-blue-600 hover:underline cursor-pointer">Inicia sesión</button>
        </span>
        <span v-else>¿No tienes cuenta? 
          <button @click="toggleForm" class="text-blue-600 hover:underline cursor-pointer">Regístrate</button>
        </span>
      </p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const username = ref('')
const email = ref('')
const password = ref('')
const isLogin = ref(false) // false = register, true = login
const router = useRouter()

const toggleForm = () => {
  isLogin.value = !isLogin.value
  // limpiar campos
  username.value = ''
  email.value = ''
  password.value = ''
}

const submitForm = async () => {
  try {
    if (!isLogin.value) {
      // Registro
      const resRegister = await fetch('http://127.0.0.1:8000/api/user/register/', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          username: username.value,
          email: email.value,
          password: password.value
        })
      })
      if (!resRegister.ok) throw new Error('Error en registro')
    }

    // Login
    const resLogin = await fetch('http://127.0.0.1:8000/api/user/login/', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        email: email.value,
        password: password.value
      })
    })

    if (!resLogin.ok) throw new Error('Error en login')

    const data = await resLogin.json()
    localStorage.setItem('token', data.access_token)
    router.push('/profile')
  } catch (err) {
    alert(err.message)
  }
}
</script>
