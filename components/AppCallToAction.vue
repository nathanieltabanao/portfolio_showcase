<template>
  <section class="bg-gradient-to-br from-slate-900 to-slate-800 py-16">
    <div class="mx-auto max-w-4xl px-6 text-center">
      <h2 class="mb-4 text-4xl font-black text-white lg:text-5xl">{{ title }}</h2>
      <p class="mb-10 text-lg text-slate-400">
        {{ description }}
      </p>
      <a
        :href="emailLink"
        class="inline-block border-2 border-white px-10 py-3 text-sm font-bold tracking-widest text-white uppercase transition-all duration-300 hover:bg-white hover:text-slate-900 active:scale-95"
      >
        {{ buttonText }}
      </a>
    </div>
  </section>
</template>

<script setup>
  import { computed } from 'vue'

  const props = defineProps({
    title: {
      type: String,
      default: "Let's Talk",
    },
    description: {
      type: String,
      default:
        'Open to opportunities in software engineering, product management, and IT consultancy.',
    },
    buttonText: {
      type: String,
      default: 'Get In Touch',
    },
  })

  const emailLink = computed(() => {
    return `mailto:nathanieltabanao@gmail.com?subject=Lets work something out!`
  })
</script>
