<template>
  <div class="min-h-screen">
    <header class="border-b border-slate-200 bg-white">
      <nav class="mx-auto flex max-w-6xl items-center justify-between px-6 py-4">
        <NuxtLink to="/" class="text-xl font-bold text-emerald-700">
          FakeStore
        </NuxtLink>
        <div class="flex items-center gap-6">
          <NuxtLink
            to="/"
            class="font-medium text-slate-600 transition hover:text-emerald-700"
          >
            Home
          </NuxtLink>
          <NuxtLink
            to="/about"
            class="font-medium text-slate-600 transition hover:text-emerald-700"
          >
            About
          </NuxtLink>
          <NuxtLink
            to="/products"
            class="rounded-lg bg-emerald-600 px-4 py-2 font-medium text-white transition hover:bg-emerald-700"
          >
            Products
          </NuxtLink>
        </div>
      </nav>
    </header>

    <main>
      <slot />
    </main>

    <footer class="mt-16 border-t border-slate-200 bg-white">
      <div class="mx-auto max-w-6xl px-6 py-6 text-center text-sm text-slate-500">
        TP Nuxt 3 - FakeStore API
      </div>
    </footer>
  </div>
</template>
