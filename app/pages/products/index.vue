<script setup lang="ts">
definePageMeta({
  layout: 'product'
})

const { data: products, pending, error } = await useFetch<
  Array<{
    id: number
    title: string
    price: number
    description: string
    category: string
    image: string
  }>
>('https://fakestoreapi.com/products')
</script>

<template>
  <section class="mx-auto max-w-6xl px-6 py-12">
    <div class="mb-10">
      <p class="text-sm font-semibold uppercase tracking-widest text-emerald-600">
        Catalog
      </p>
      <h1 class="mt-2 text-4xl font-bold text-slate-900">
        Our products
      </h1>
    </div>

    <p v-if="pending" class="py-12 text-center text-slate-500">
      Loading products...
    </p>
    <p v-else-if="error" class="rounded-lg bg-red-50 p-4 text-red-700">
      Unable to load products. Please try again.
    </p>
    <div v-else class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
      <ProductCard
        v-for="product in products"
        :key="product.id"
        :product="product"
      />
    </div>
  </section>
</template>
