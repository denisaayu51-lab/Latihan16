<template>
  <Layout>
    <div class="flex items-center justify-between mb-4">
      <h2 class="text-xl sm:text-2xl font-bold">Daftar User</h2>
      <RouterLink
        to="/add"
        class="bg-blue-600 hover:bg-blue-700 text-white text-sm px-3 py-2 rounded transition"
      >
        + Tambah User
      </RouterLink>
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
            <th class="py-3 px-4 text-right text-sm font-semibold text-gray-600">Aksi</th>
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
            <td class="py-2 px-4 text-right">
              <div class="flex justify-end gap-2">
                <RouterLink
                  :to="`/edit/${user.id}`"
                  class="text-sm text-blue-600 hover:underline"
                >
                  Edit
                </RouterLink>
                <button
                  @click="deleteUser(user.id)"
                  :disabled="deletingId === user.id"
                  class="text-sm text-red-600 hover:underline disabled:opacity-50"
                >
                  {{ deletingId === user.id ? 'Menghapus...' : 'Hapus' }}
                </button>
              </div>
            </td>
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
        <div class="min-w-0 flex-1">
          <p class="font-medium text-gray-800 truncate">{{ user.name }}</p>
          <p class="text-sm text-gray-500 truncate">{{ user.email }}</p>
        </div>
        <div class="flex flex-col gap-1 text-sm flex-shrink-0">
          <RouterLink :to="`/edit/${user.id}`" class="text-blue-600 hover:underline">
            Edit
          </RouterLink>
          <button
            @click="deleteUser(user.id)"
            :disabled="deletingId === user.id"
            class="text-red-600 hover:underline disabled:opacity-50"
          >
            Hapus
          </button>
        </div>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import Layout from '../components/Layout.vue'

const API_URL = 'https://6a471930a268c8be2ce877f0.mockapi.io/users'

const users = ref([])
const loading = ref(true)
const deletingId = ref(null)

const fetchUsers = async () => {
  loading.value = true
  const res = await fetch(API_URL)
  users.value = await res.json()
  loading.value = false
}

const deleteUser = async (id) => {
  if (!confirm('Yakin mau hapus user ini?')) return
  deletingId.value = id
  try {
    await fetch(`${API_URL}/${id}`, { method: 'DELETE' })
    users.value = users.value.filter((u) => u.id !== id)
  } finally {
    deletingId.value = null
  }
}

onMounted(fetchUsers)
</script>