<template>
    <div class="login-container">
      <h2>Login</h2>
  
      <form @submit.prevent="handleLogin">
        <div>
          <label>Email</label>
          <input v-model="email" type="email" required>
        </div>
  
        <div>
          <label>Password</label>
          <input v-model="password" type="password" required>
        </div>
  
        <button>Login</button>
      </form>
  
      <p v-if="error" style="color:red;">{{ error }}</p>
    </div>
  </template>
  
  <script setup>
  import { ref } from 'vue'
  import axios from 'axios'
  import { useRouter } from 'vue-router'
  
  const email = ref("")
  const password = ref("")
  const error = ref("")
  const router = useRouter()
  
  async function handleLogin() {
    error.value = ""
  
    try {
      const res = await axios.post("http://127.0.0.01:8000/api/login", {
        email: email.value,
        password: password.value
      })
  
      // Save token
      localStorage.setItem("token", res.data.token)
  
      // Redirect to home
      router.push("/")
    } catch (err) {
      error.value = "Login failed. Check your email or password."
    }
  }
  </script>
  
  <style>
  .login-container {
    width: 300px;
    margin: 20px auto;
  }
  </style>
  