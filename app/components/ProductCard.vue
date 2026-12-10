<script setup lang="ts">
defineProps<{
  product: {
    id: number
    title: string
    price: number
    description: string
    category: string
    image: string
  }
}>()
</script>

<template>
  <article class="flex h-full flex-col overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm transition hover:-translate-y-1 hover:shadow-lg">
    <div class="flex h-52 items-center justify-center bg-white p-6">
      <img
        :src="product.image"
        :alt="product.title"
        class="max-h-full max-w-full object-contain"
      >
    </div>
    <div class="flex flex-1 flex-col p-5">
      <p class="mb-2 text-xs font-semibold uppercase tracking-wide text-emerald-600">
        {{ product.category }}
      </p>
      <h2 class="mb-3 line-clamp-2 text-lg font-semibold text-slate-800">
        {{ product.title }}
      </h2>
      <p class="mt-auto mb-4 text-xl font-bold text-slate-900">
        ${{ product.price.toFixed(2) }}
      </p>
      <NuxtLink
        :to="`/products/${product.id}`"
        class="rounded-lg bg-emerald-600 px-4 py-2 text-center font-medium text-white transition hover:bg-emerald-700"
      >
        View details
      </NuxtLink>
    </div>
  </article>
</template>
