<script setup>
import HelloWorld from './components/HelloWorld.vue'
</script>

<template>
  <div class="min-h-screen bg-gray-100 flex flex-col items-center justify-center">
    
    <!-- Logo Section -->
    <div class="flex gap-10 mb-10">
      <a href="https://vite.dev" target="_blank">
        <img
          src="/vite.svg"
          alt="Vite logo"
          class="h-24 p-6 transition duration-300 hover:drop-shadow-[0_0_25px_rgba(100,108,255,0.6)]"
        />
      </a>

      <a href="https://vuejs.org/" target="_blank">
        <img
          src="./assets/vue.svg"
          alt="Vue logo"
          class="h-24 p-6 transition duration-300 hover:drop-shadow-[0_0_25px_rgba(66,184,131,0.6)]"
        />
      </a>
    </div>

    <!-- Component -->
    <div class="bg-white shadow-lg rounded-2xl p-8">
      <HelloWorld msg="Vite + Vue + Tailwind 🚀" />
    </div>

  </div>
</template>