<script setup lang="ts">
definePageMeta({
  layout: 'product'
})

const route = useRoute()

const { data: product, pending, error } = await useFetch<{
  id: number
  title: string
  price: number
  description: string
  category: string
  image: string
}>(`https://fakestoreapi.com/products/${route.params.id}`)
</script>

<template>
  <section class="mx-auto max-w-6xl px-6 py-12">
    <p v-if="pending" class="py-12 text-center text-slate-500">
      Loading product...
    </p>
    <p v-else-if="error || !product" class="rounded-lg bg-red-50 p-4 text-red-700">
      Unable to load this product.
    </p>
    <ProductDetails v-else :product="product" />
  </section>
</template>
