<template>
  <div>
    <!-- Hero Section -->
    <section class="bg-green-100 py-16">
      <div class="container mx-auto text-center px-4">
        <h1 class="text-4xl font-bold text-green-700 mb-4">
          Fresh Groceries Delivered to You 🛒
        </h1>
        <p class="text-gray-600 mb-6">
          Shop fresh fruits, vegetables, and daily essentials at the best
          prices.
        </p>
        <RouterLink
          to="/products"
          class="bg-green-600 text-white px-6 py-3 rounded-lg hover:bg-green-700 transition"
        >
          Shop Now
        </RouterLink>
      </div>
    </section>

    <!-- Categories -->
    <section class="py-12">
      <div class="container mx-auto px-4">
        <h2 class="text-2xl font-semibold mb-6 text-center">
          Shop by Category
        </h2>

        <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
          <div
            class="bg-white shadow rounded-lg p-6 text-center hover:shadow-lg transition"
          >
            🥦 Vegetables
          </div>
          <div
            class="bg-white shadow rounded-lg p-6 text-center hover:shadow-lg transition"
          >
            🍎 Fruits
          </div>
          <div
            class="bg-white shadow rounded-lg p-6 text-center hover:shadow-lg transition"
          >
            🥛 Dairy
          </div>
          <div
            class="bg-white shadow rounded-lg p-6 text-center hover:shadow-lg transition"
          >
            🥩 Meat
          </div>
        </div>
      </div>
    </section>

    <!-- Featured Products -->
    <section class="bg-gray-100 py-12">
      <div class="container mx-auto px-4">
        <h2 class="text-2xl font-semibold mb-6 text-center">
          Featured Products
        </h2>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <div class="bg-white p-6 rounded-lg shadow">
            <h3 class="font-semibold">Fresh Apples</h3>
            <p class="text-gray-500">$2.99 / kg</p>
          </div>

          <div class="bg-white p-6 rounded-lg shadow">
            <h3 class="font-semibold">Organic Milk</h3>
            <p class="text-gray-500">$1.49 / bottle</p>
          </div>

          <div class="bg-white p-6 rounded-lg shadow">
            <h3 class="font-semibold">Fresh Chicken</h3>
            <p class="text-gray-500">$4.99 / kg</p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>
