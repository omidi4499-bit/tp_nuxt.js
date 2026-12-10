<script setup lang="ts">
definePageMeta({
  layout: 'default'
})
</script>

<template>
  <section class="mx-auto flex max-w-6xl flex-col items-center px-6 py-24 text-center">
    <p class="mb-4 text-sm font-semibold uppercase tracking-widest text-emerald-600">
      Nuxt 3 Store
    </p>
    <h1 class="max-w-3xl text-5xl font-bold leading-tight text-slate-900">
      Discover products from FakeStore API
    </h1>
    <p class="mt-6 max-w-2xl text-lg leading-8 text-slate-600">
      A simple product catalog built with Nuxt 3, Vue and Tailwind CSS.
    </p>
    <NuxtLink
      to="/products"
      class="mt-8 rounded-lg bg-emerald-600 px-6 py-3 font-semibold text-white shadow-sm transition hover:bg-emerald-700"
    >
      Browse products
    </NuxtLink>
  </section>
</template>
