<template>
    <form @submit.prevent="submitTask" class="bg-white p-6 rounded-lg shadow-md max-w-lg mx-auto mt-6 space-y-4">
      <h2 class="text-2xl font-semibold text-gray-800 mb-4 text-center">Add New Task</h2>
  
      <!-- Title -->
      <div>
        <label class="block text-gray-700 font-medium mb-1">Title</label>
        <input
          type="text"
          v-model="title"
          required
          placeholder="Enter task title"
          class="w-full border rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500"
        />
      </div>
  
      <!-- Description -->
      <div>
        <label class="block text-gray-700 font-medium mb-1">Description</label>
        <textarea
          v-model="description"
          required
          placeholder="Enter task description"
          class="w-full border rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500"
          rows="4"
        ></textarea>
      </div>
  
      <!-- Completed Checkbox -->
      <div class="flex items-center gap-2">
        <input type="checkbox" v-model="completed" class="form-checkbox h-5 w-5 text-indigo-600" />
        <label class="text-gray-700 font-medium">Completed</label>
      </div>
  
      <!-- Buttons -->
      <div class="flex justify-center gap-4 mt-2">
        <button
          type="submit"
          class="bg-indigo-600 text-white px-6 py-2 rounded hover:bg-indigo-700 transition"
        >
          Add Task
        </button>
      </div>
  
      <!-- Messages -->
      <p v-if="message" class="text-green-600 font-medium text-center mt-2">{{ message }}</p>
      <p v-if="error" class="text-red-600 font-medium text-center mt-2">{{ error }}</p>
    </form>
  </template>
  
  <script setup>
  import { ref } from "vue";
  import { useRouter } from 'vue-router'
  import axios from "axios";
  
  const title = ref("");
  const description = ref("");
  const completed = ref(false);
  const message = ref("");
  const error = ref("");
  const router = useRouter()
  
  const submitTask = async () => {
    message.value = "";
    error.value = "";
  
    const token = localStorage.getItem("token");
    if (!token) {
      error.value = "You are not logged in!";
      return;
    }
  
    try {
      const res = await axios.post(
        "http://127.0.0.1:8000/api/tasks",
        {
          title: title.value,
          description: description.value,
          completed: completed.value,
        },
        {
          headers: {
            Authorization: `Bearer ${token}`,
          },
        }
      );
  
      if (res.status === 200 || res.status === 201) {
        message.value = "Task created successfully!";
        // Clear form
        title.value = "";
        description.value = "";
        completed.value = false;
  
        // Redirect to home
        router.push("/")
      }
    } catch (err) {
      console.error(err);
      error.value = "Failed to create task.";
    }
  };
  </script>
  