<template>
  <header class="sticky top-0 z-50 border-b border-gray-100 bg-white/90 backdrop-blur-md">
    <nav class="mx-auto flex max-w-6xl items-center justify-between px-6 py-4">
      <NuxtLink to="/" class="text-sm font-black tracking-widest text-gray-900 uppercase">
        NT
      </NuxtLink>
      <div class="flex items-center gap-10">
        <NuxtLink
          to="/"
          class="text-xs font-semibold tracking-widest text-gray-500 uppercase transition-colors duration-200 hover:text-gray-900"
        >
          Home
        </NuxtLink>
        <NuxtLink
          to="/about"
          class="text-xs font-semibold tracking-widest text-gray-500 uppercase transition-colors duration-200 hover:text-gray-900"
        >
          About Me
        </NuxtLink>
      </div>
    </nav>
  </header>
</template>
