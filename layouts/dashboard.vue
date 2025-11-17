<template>
  <div class="flex min-h-screen">
    <!-- Sidebar -->
    <aside class="w-64 bg-gray-100 p-4 border-r">
      <h2 class="text-xl font-bold mb-6">Dashboard</h2>

      <nav class="flex flex-col gap-2">
        <ULink to="/dashboard" active-class="font-bold">
          Home
        </ULink>
        <ULink to="/dashboard/stats" active-class="font-bold">
          Statistici
        </ULink>
      </nav>
    </aside>

    <!-- Content -->
    <main class="flex-1 p-6">
      <slot />
    </main>
  </div>
</template>
