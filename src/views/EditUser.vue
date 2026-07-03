<template>
  <Layout>
    <h2 class="text-xl sm:text-2xl font-bold mb-6">Edit User</h2>

    <div v-if="loading" class="text-gray-500">Loading...</div>

    <form
      v-else
      @submit.prevent="updateUser"
      class="bg-white rounded-lg shadow p-5 sm:p-6 space-y-4 max-w-md"
    >
      <div>
        <label class="block text-sm font-medium text-gray-700 mb-1">Nama</label>
        <input
          v-model="form.name"
          type="text"
          class="border border-gray-300 rounded p-2 w-full text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
          required
        />
      </div>

      <div>
        <label class="block text-sm font-medium text-gray-700 mb-1">Email</label>
        <input
          v-model="form.email"
          type="email"
          class="border border-gray-300 rounded p-2 w-full text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
          required
        />
      </div>

      <div>
        <label class="block text-sm font-medium text-gray-700 mb-1">Avatar (URL)</label>
        <input
          v-model="form.avatar"
          type="text"
          class="border border-gray-300 rounded p-2 w-full text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
      </div>

      <div class="flex gap-2 pt-2">
        <button
          type="submit"
          :disabled="submitting"
          class="bg-blue-600 hover:bg-blue-700 disabled:bg-blue-300 text-white px-4 py-2 rounded text-sm transition"
        >
          {{ submitting ? 'Menyimpan...' : 'Update' }}
        </button>
        <RouterLink
          to="/"
          class="px-4 py-2 rounded text-sm border border-gray-300 text-gray-600 hover:bg-gray-100 transition"
        >
          Batal
        </RouterLink>
      </div>
    </form>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import Layout from '../components/Layout.vue'
import { useRoute, useRouter } from 'vue-router'

const API_URL = 'https://6a471930a268c8be2ce877f0.mockapi.io/users'

const route = useRoute()
const router = useRouter()

const form = ref({ name: '', email: '', avatar: '' })
const loading = ref(true)
const submitting = ref(false)

onMounted(async () => {
  const res = await fetch(`${API_URL}/${route.params.id}`)
  const data = await res.json()
  form.value = { name: data.name, email: data.email, avatar: data.avatar }
  loading.value = false
})

const updateUser = async () => {
  submitting.value = true
  try {
    await fetch(`${API_URL}/${route.params.id}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form.value)
    })
    router.push('/')
  } finally {
    submitting.value = false
  }
}
</script>