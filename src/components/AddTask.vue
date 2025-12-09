<script setup>
import { RouterLink } from 'vue-router'
</script>
<template>
    <button class="bg-indigo-600 text-white px-4 py-2 rounded hover:bg-indigo-700 transition"><router-link to="/task-create">Add Task</router-link></button>
</template>