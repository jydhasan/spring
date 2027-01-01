<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface Student {
  id: number
  name: string
  email: string
  course?: string
}

const students = ref<Student[]>([])
const loading = ref(true)
const error = ref('')

onMounted(async () => {
  try {
    const res = await fetch('/api/students')
    if (!res.ok) throw new Error(`Server error: ${res.status}`)
    students.value = await res.json()
  } catch (e) {
    error.value = e instanceof Error ? e.message : 'ডেটা লোড হয়নি'
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <h1>Students</h1>

  <p v-if="loading">লোড হচ্ছে...</p>
  <p v-else-if="error">{{ error }}</p>
  <p v-else-if="students.length === 0">কোনো ডেটা নেই</p>

  <table v-else border="1" cellpadding="8">
    <thead>
      <tr>
        <th>ID</th>
        <th>Name</th>
        <th>Email</th>
        <th>Course</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="s in students" :key="s.id">
        <td>{{ s.id }}</td>
        <td>{{ s.name }}</td>
        <td>{{ s.email }}</td>
        <td>{{ s.course ?? '-' }}</td>
      </tr>
    </tbody>
  </table>
</template>