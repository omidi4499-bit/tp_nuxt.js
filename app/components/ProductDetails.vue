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
  <article class="grid gap-10 rounded-2xl border border-slate-200 bg-white p-6 shadow-sm md:grid-cols-2 md:p-10">
    <div class="flex min-h-96 items-center justify-center rounded-xl bg-slate-100 p-8">
      <img
        :src="product.image"
        :alt="product.title"
        class="max-h-96 max-w-full object-contain"
      >
    </div>
    <div class="flex flex-col justify-center">
      <p class="mb-3 text-sm font-semibold uppercase tracking-wide text-emerald-600">
        {{ product.category }}
      </p>
      <h1 class="mb-5 text-3xl font-bold text-slate-900">
        {{ product.title }}
      </h1>
      <p class="mb-6 text-3xl font-bold text-emerald-700">
        ${{ product.price.toFixed(2) }}
      </p>
      <p class="mb-8 leading-7 text-slate-600">
        {{ product.description }}
      </p>
      <NuxtLink
        to="/products"
        class="w-fit rounded-lg border border-emerald-600 px-5 py-2.5 font-medium text-emerald-700 transition hover:bg-emerald-50"
      >
        Back to products
      </NuxtLink>
    </div>
  </article>
</template>
