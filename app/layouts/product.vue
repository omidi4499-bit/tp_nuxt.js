<template>
  <div class="min-h-screen">
    <header class="border-b border-slate-200 bg-white">
      <nav class="mx-auto flex max-w-6xl items-center justify-between px-6 py-4">
        <NuxtLink to="/" class="text-xl font-bold text-emerald-700">
          FakeStore
        </NuxtLink>
        <NuxtLink
          to="/products"
          class="font-medium text-slate-600 transition hover:text-emerald-700"
        >
          All products
        </NuxtLink>
      </nav>
    </header>

    <main>
      <slot />
    </main>

    <footer class="mt-16 border-t border-slate-200 bg-white">
      <div class="mx-auto max-w-6xl px-6 py-6 text-center text-sm text-slate-500">
        TP Nuxt 3 - Products
      </div>
    </footer>
  </div>
</template>
