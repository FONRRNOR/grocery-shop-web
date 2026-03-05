<script setup>
import { ref } from 'vue'

defineProps({
  msg: String,
})

const count = ref(0)
</script>

<template>
  <div class="text-center space-y-6">
    
    <!-- Title -->
    <h1 class="text-4xl font-bold text-gray-800">
      {{ msg }}
    </h1>

    <!-- Card -->
    <div class="bg-gray-50 shadow-md rounded-2xl p-6 space-y-4">
      
      <button
        type="button"
        @click="count++"
        class="px-6 py-3 bg-green-500 text-white font-semibold rounded-xl shadow hover:bg-green-600 active:scale-95 transition"
      >
        Count is {{ count }}
      </button>

      <p class="text-gray-600">
        Edit
        <code class="bg-gray-200 px-2 py-1 rounded text-sm">
          components/HelloWorld.vue
        </code>
        to test HMR
      </p>
    </div>

    <!-- Links -->
    <p class="text-gray-600">
      Check out
      <a
        href="https://vuejs.org/guide/quick-start.html#local"
        target="_blank"
        class="text-green-600 font-medium hover:underline"
      >
        create-vue
      </a>
      , the official Vue + Vite starter
    </p>

    <p class="text-gray-600">
      Learn more about IDE Support for Vue in the
      <a
        href="https://vuejs.org/guide/scaling-up/tooling.html#ide-support"
        target="_blank"
        class="text-green-600 font-medium hover:underline"
      >
        Vue Docs Scaling up Guide
      </a>.
    </p>

    <p class="text-gray-400 text-sm">
      Click on the Vite and Vue logos to learn more
    </p>

  </div>
</template>