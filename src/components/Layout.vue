<template>
  <div class="min-h-screen flex flex-col bg-gray-50">
    <header class="bg-blue-600 text-white px-4 sm:px-6 py-4 shadow">
      <div class="max-w-4xl mx-auto flex items-center justify-between">
        <h1 class="text-lg sm:text-xl font-bold">👥 User Manager</h1>
        <nav class="flex gap-2 sm:gap-4 text-sm sm:text-base">
          <RouterLink
            to="/"
            class="px-3 py-1.5 rounded hover:bg-blue-700 transition"
            active-class="bg-blue-800"
          >
            Daftar User
          </RouterLink>
          <RouterLink
            to="/add"
            class="px-3 py-1.5 rounded hover:bg-blue-700 transition"
            active-class="bg-blue-800"
          >
            + Tambah User
          </RouterLink>
        </nav>
      </div>
    </header>

    <main class="flex-1 px-4 sm:px-6 py-6">
      <div class="max-w-4xl mx-auto">
        <slot />
      </div>
    </main>
  </div>
</template>