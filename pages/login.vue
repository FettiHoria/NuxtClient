<script setup>
const email = ref("")
const password = ref("")

const login = () => {
  console.log("Login:", email.value, password.value)
}
</script>

<template>
  <div class="flex items-center justify-center min-h-screen bg-gray-50">
    <UCard class="w-full max-w-sm">
      <h1 class="text-2xl font-bold mb-4">Login</h1>

      <UForm @submit="login">
        <UFormGroup label="Email">
          <UInput v-model="email" type="email" />
        </UFormGroup>

        <UFormGroup label="Parolă" class="mt-4">
          <UInput v-model="password" type="password" />
        </UFormGroup>

        <UButton type="submit" class="mt-6 w-full">
          Login
        </UButton>
      </UForm>
    </UCard>
  </div>
</template>
