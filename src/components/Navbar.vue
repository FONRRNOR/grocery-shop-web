```vue
<template>
  <nav
    class="sticky top-0 z-50 backdrop-blur-md mt-[5px] shadow-sm bg-white/80 border-b border-gray-200"
  >
    <div class="w-full mx-auto flex items-center h-16 px-10">
      <!-- LEFT : Dropdown + Logo -->
      <div class="flex items-center gap-3 flex-1">
        <!-- Dropdown Menu -->
        <div class="relative hidden md:block">
          <button
            @click="mobileOpen = !mobileOpen"
            class="p-2 rounded-md hover:bg-gray-100 transition"
          >
            ☰
          </button>

          <!-- Dropdown -->
          <transition
            enter-active-class="transition duration-200 ease-out"
            enter-from-class="opacity-0 translate-y-1"
            enter-to-class="opacity-100 translate-y-0"
            leave-active-class="transition duration-150 ease-in"
            leave-from-class="opacity-100 translate-y-0"
            leave-to-class="opacity-0 translate-y-1"
          >
            <div
              v-if="mobileOpen"
              class="absolute top-12 left-0 w-40 bg-white border border-gray-200 rounded-lg shadow-lg py-2"
            >
              <RouterLink
                v-for="link in navLinks"
                :key="link.to"
                :to="link.to"
                @click="mobileOpen = false"
                class="block px-4 py-2 text-md text-gray-600 hover:bg-gray-100 hover:text-[#485935]"
              >
                {{ link.label }}
              </RouterLink>
            </div>
          </transition>
        </div>

        <!-- Logo -->
        <RouterLink to="/" class="flex items-center ml-8">
          <span class="font-extrabold text-3xl text-[#015959]">
            Groceria.
          </span>
        </RouterLink>
      </div>

      <!-- CENTER : Search -->
      <div class="hidden md:flex justify-center flex-1">
        <div
          class="flex items-center bg-gray-100 rounded-full px-4 py-2 gap-2 w-full max-w-md"
        >
          <input
            v-model="searchQuery"
            type="text"
            placeholder="Search products..."
            class="bg-transparent outline-none text-md flex-1"
          />
        </div>
      </div>

      <!-- RIGHT : Login + Cart -->
      <div class="flex items-center gap-3 flex-1 justify-end">
        <RouterLink
          to="/login"
          class="hidden md:inline-flex items-center text-gray-500 hover:text-green-600 transition-colors"
        >
          <span class="text-sm font-medium">Login</span>
        </RouterLink>

        <!-- Cart -->
        <RouterLink
          to="/cart"
          class="relative p-2 rounded-full hover:bg-gray-100 transition-colors"
        >
          🛒
          <span
            v-if="totalItems > 0"
            class="absolute -top-1 -right-1 w-5 h-5 rounded-full bg-red-500 text-white text-xs flex items-center justify-center font-bold"
          >
            {{ totalItems }}
          </span>
        </RouterLink>

        <!-- Mobile Menu Button -->
        <button class="md:hidden p-2" @click="mobileOpen = !mobileOpen">
          {{ mobileOpen ? "✕" : "☰" }}
        </button>
      </div>
    </div>

    <!-- MOBILE MENU -->
    <transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="opacity-0 -translate-y-2"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-2"
    >
      <div
        v-if="mobileOpen"
        class="md:hidden bg-white border-t px-4 py-3 space-y-2"
      >
        <!-- Mobile Search -->
        <div
          class="flex items-center bg-gray-100 rounded-full px-3 py-1.5 gap-2"
        >
          <input
            type="text"
            placeholder="Search products..."
            class="bg-transparent outline-none text-xs flex-1"
          />
        </div>

        <!-- Links (เหมือน Desktop) -->
        <RouterLink
          v-for="link in navLinks"
          :key="link.to"
          :to="link.to"
          @click="mobileOpen = false"
          class="block text-xs font-medium text-gray-600 hover:text-[#485935] py-1"
        >
          {{ link.label }}
        </RouterLink>
      </div>
    </transition>
  </nav>
</template>

<script setup>
import { ref } from "vue";
import { useRoute } from "vue-router";

const route = useRoute();

const mobileOpen = ref(false);
const searchQuery = ref("");
const totalItems = ref(2);

const navLinks = [
  { to: "/", label: "Home" },
  { to: "/products", label: "Shop" },
  { to: "/products?category=promotions", label: "Promotions" },
];

const isActive = (path) => {
  return route.path === path;
};
</script>
```
