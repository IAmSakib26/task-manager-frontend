<script setup>
import { ref, reactive, onMounted } from 'vue';
import axios from 'axios';
import AddTask from '@/components/AddTask.vue';

const tasks = ref([]);
const editingTaskId = ref(null); // store currently editing task id
const editForm = reactive({
  title: '',
  description: '',
  completed: false,
});

const token = localStorage.getItem("token");

const fetchTasks = async () => {
  if (!token) return;

  try {
    const res = await axios.get('http://127.0.0.1:8000/api/tasks', {
      headers: { Authorization: `Bearer ${token}` }
    });

    if (res.status === 200) {
      tasks.value = res.data.data;
    }
  } catch (err) {
    console.error("Failed to fetch tasks:", err);
  }
};

onMounted(fetchTasks);

// start editing a task
const startEdit = (task) => {
  editingTaskId.value = task.id;
  editForm.title = task.title;
  editForm.description = task.description;
  editForm.completed = task.completed;
};

// cancel editing
const cancelEdit = () => {
  editingTaskId.value = null;
};

// submit update
const submitEdit = async () => {
  try {
    const res = await axios.put(
      `http://127.0.0.1:8000/api/tasks/${editingTaskId.value}`,
      {
        title: editForm.title,
        description: editForm.description,
        completed: editForm.completed,
      },
      {
        headers: { Authorization: `Bearer ${token}` }
      }
    );

    if (res.status === 200) {
      // update the task in local array
      const index = tasks.value.findIndex(t => t.id === editingTaskId.value);
      if (index !== -1) {
        tasks.value[index] = res.data; // assuming API returns updated task
      }
      editingTaskId.value = null;
    }
  } catch (err) {
    console.error("Failed to update task:", err);
  }
};
</script>

<template>
  <div class="max-w-4xl mx-auto p-4">
    <!-- Add Task Component -->
    <AddTask />

    <!-- Tasks List -->
    <div class="grid gap-6 mt-6">
      <div
        v-for="task in tasks"
        :key="task.id"
        class="bg-white shadow-md rounded-lg p-6 hover:shadow-lg transition duration-300"
      >
        <!-- Edit Form -->
        <div v-if="editingTaskId === task.id" class="space-y-3">
          <input
            v-model="editForm.title"
            class="w-full border rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500"
            placeholder="Title"
          />
          <textarea
            v-model="editForm.description"
            class="w-full border rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-500"
            placeholder="Description"
          ></textarea>
          <label class="inline-flex items-center gap-2">
            <input type="checkbox" v-model="editForm.completed" class="form-checkbox h-5 w-5 text-indigo-600" />
            Completed
          </label>
          <div class="flex gap-2">
            <button
              @click="submitEdit"
              class="bg-indigo-600 text-white px-4 py-2 rounded hover:bg-indigo-700 transition"
            >
              Save
            </button>
            <button
              @click="cancelEdit"
              class="bg-gray-300 px-4 py-2 rounded hover:bg-gray-400 transition"
            >
              Cancel
            </button>
          </div>
        </div>

        <!-- Normal Task View -->
        <div v-else>
          <div class="flex justify-between items-start">
            <h2 class="text-xl font-semibold text-gray-800">{{ task.title }}</h2>
            <button
              @click="startEdit(task)"
              class="text-indigo-600 hover:text-indigo-800 font-medium"
            >
              Edit
            </button>
          </div>
          <p class="text-gray-600 mt-2">{{ task.description }}</p>
          <p class="mt-2">
            <span
              class="px-2 py-1 rounded-full text-sm font-semibold"
              :class="task.completed ? 'bg-green-200 text-green-800' : 'bg-yellow-200 text-yellow-800'"
            >
              {{ task.completed ? 'Completed' : 'Pending' }}
            </span>
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.task-item {
  border: 1px solid #ccc;
  padding: 10px;
  margin-bottom: 10px;
}
.task-item h1 {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
button {
  margin-left: 5px;
}
</style>
