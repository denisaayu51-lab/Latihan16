<template>
  <Layout>
    <div class="flex items-center justify-between mb-4">
      <h2 class="text-xl sm:text-2xl font-bold">Daftar User</h2>
    </div>

    <div v-if="loading" class="text-gray-500 text-center py-10">
      Loading...
    </div>

    <div v-else-if="users.length === 0" class="text-gray-500 text-center py-10">
      Belum ada data user.
    </div>

    <!-- Tabel untuk layar medium ke atas -->
    <div v-else class="hidden sm:block overflow-x-auto bg-white rounded-lg shadow">
      <table class="min-w-full">
        <thead class="bg-gray-100">
          <tr>
            <th class="py-3 px-4 text-left text-sm font-semibold text-gray-600">Avatar</th>
            <th class="py-3 px-4 text-left text-sm font-semibold text-gray-600">Nama</th>
            <th class="py-3 px-4 text-left text-sm font-semibold text-gray-600">Email</th>
          </tr>
        </thead>
        <tbody>
          <tr
            v-for="user in users"
            :key="user.id"
            class="border-t hover:bg-gray-50 transition"
          >
            <td class="py-2 px-4">
              <img :src="user.avatar" alt="Avatar" class="w-10 h-10 rounded-full object-cover" />
            </td>
            <td class="py-2 px-4 text-sm text-gray-800">{{ user.name }}</td>
            <td class="py-2 px-4 text-sm text-gray-600">{{ user.email }}</td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Card list untuk layar kecil (mobile) -->
    <div v-if="!loading && users.length > 0" class="sm:hidden space-y-3">
      <div
        v-for="user in users"
        :key="user.id"
        class="bg-white rounded-lg shadow p-4 flex items-center gap-3"
      >
        <img :src="user.avatar" alt="Avatar" class="w-12 h-12 rounded-full object-cover flex-shrink-0" />
        <div class="min-w-0">
          <p class="font-medium text-gray-800 truncate">{{ user.name }}</p>
          <p class="text-sm text-gray-500 truncate">{{ user.email }}</p>
        </div>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import Layout from '../components/Layout.vue'

const users = ref([])
const loading = ref(true)

onMounted(async () => {
  const res = await fetch('https://6a471930a268c8be2ce877f0.mockapi.io/users')
  users.value = await res.json()
  loading.value = false
})
</script>