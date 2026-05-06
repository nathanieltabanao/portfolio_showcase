<template>
  <div>
    <!-- Hero — Full Screen -->
    <section class="relative flex h-[84vh] flex-col justify-center">
      <div class="mx-auto w-full max-w-6xl px-6">
        <p
          class="animate-fade-in mb-1 text-2xl font-light tracking-tight text-gray-400 lg:text-3xl"
        >
          HI, I'M
        </p>
        <h1
          class="animate-fade-in mb-6 text-8xl font-black tracking-tight text-gray-900 lg:text-9xl"
        >
          NATE
          <span class="text-amber-400">.</span>
        </h1>
        <div class="animate-fade-in-delay mb-6 flex items-center gap-4">
          <div class="h-px w-10 bg-amber-400"></div>
          <p class="text-xs font-bold tracking-widest text-gray-500 uppercase">
            Software Engineer · UX Designer · Product Manager
          </p>
        </div>
        <p class="animate-fade-in-delay max-w-xl text-lg leading-relaxed text-gray-600">
          Results-oriented IT professional with hands-on experience across fullstack development, UX
          design, and product management. I enjoy turning ideas into working products that solve
          real business problems and feel good to use.
        </p>
      </div>

      <!-- Scroll indicator -->
      <div class="absolute bottom-6 left-1/2 -translate-x-1/2 transform animate-bounce">
        <div class="flex h-10 w-6 justify-center rounded-full border-2 border-gray-300">
          <div class="mt-2 h-3 w-1 animate-pulse rounded-full bg-gray-300"></div>
        </div>
      </div>
    </section>

    <!-- 01 — Design & Development -->
    <section
      ref="section1"
      class="scroll-section translate-y-20 bg-black px-6 py-20 opacity-0 transition-all duration-1000 ease-out"
    >
      <div class="mx-auto max-w-6xl">
        <div class="grid items-center gap-16 lg:grid-cols-2">
          <!-- Left — Content -->
          <div class="space-y-6">
            <span class="text-xs font-black tracking-widest text-amber-400 uppercase">01</span>
            <h2 class="text-5xl leading-none font-black text-white lg:text-6xl">
              Design &
              <br />
              Development
            </h2>
            <p class="text-lg leading-relaxed text-gray-400">
              I design and build user-facing applications and the systems behind them — from
              wireframes to deployed code. My focus is on clean experiences backed by reliable,
              maintainable fullstack architecture across Vue.js, C# .NET, and Node.js.
            </p>
          </div>

          <!-- Right — Code mockup -->
          <div class="relative">
            <div class="rounded-xl bg-gray-900 shadow-2xl ring-1 ring-white/10">
              <!-- Window chrome -->
              <div class="flex items-center gap-2 border-b border-white/10 px-5 py-4">
                <div class="h-3 w-3 rounded-full bg-red-500/80"></div>
                <div class="h-3 w-3 rounded-full bg-yellow-500/80"></div>
                <div class="h-3 w-3 rounded-full bg-green-500/80"></div>
                <span class="ml-4 text-xs text-gray-500">App.vue</span>
              </div>
              <!-- Code body -->
              <div class="space-y-1 p-6 font-mono text-sm">
                <div class="flex gap-3">
                  <span class="w-4 text-right text-gray-600 select-none">1</span>
                  <span>
                    <span class="text-purple-400">import</span>
                    <span class="text-blue-400">&#123; createApp &#125;</span>
                    <span class="text-purple-400">from</span>
                    <span class="text-green-400">'vue'</span>
                  </span>
                </div>
                <div class="flex gap-3">
                  <span class="w-4 text-right text-gray-600 select-none">2</span>
                  <span>
                    <span class="text-purple-400">import</span>
                    <span class="text-yellow-300">App</span>
                    <span class="text-purple-400">from</span>
                    <span class="text-green-400">'./App.vue'</span>
                  </span>
                </div>
                <div class="flex gap-3">
                  <span class="w-4 text-right text-gray-600 select-none">3</span>
                </div>
                <div class="flex gap-3">
                  <span class="w-4 text-right text-gray-600 select-none">4</span>
                  <span>
                    <span class="text-blue-400">createApp</span>
                    <span class="text-gray-300">(</span>
                    <span class="text-yellow-300">App</span>
                    <span class="text-gray-300">)</span>
                  </span>
                </div>
                <div class="flex gap-3">
                  <span class="w-4 text-right text-gray-600 select-none">5</span>
                  <span>
                    <span class="ml-4 text-gray-300">.</span>
                    <span class="text-blue-400">mount</span>
                    <span class="text-gray-300">(</span>
                    <span class="text-green-400">'#app'</span>
                    <span class="text-gray-300">)</span>
                  </span>
                </div>
                <div class="mt-3 flex gap-3">
                  <span class="w-4 text-right text-gray-600 select-none">6</span>
                  <span class="inline-block h-4 w-px animate-pulse bg-amber-400"></span>
                </div>
              </div>
            </div>
            <!-- Ambient glow -->
            <div
              class="pointer-events-none absolute -right-6 -bottom-6 h-40 w-40 rounded-full bg-amber-400/10 blur-3xl"
            ></div>
          </div>
        </div>
      </div>
    </section>

    <!-- 02 — Product & Project Management -->
    <section
      ref="section2"
      class="scroll-section translate-y-20 px-6 py-20 opacity-0 transition-all duration-1000 ease-out"
    >
      <div class="mx-auto max-w-6xl">
        <div class="grid items-center gap-16 lg:grid-cols-2">
          <!-- Left — Wireframe mockup -->
          <div class="relative">
            <div class="rounded-xl border border-gray-200 bg-white p-8 shadow-lg">
              <div class="space-y-5">
                <div class="rounded-lg border border-gray-200 p-4">
                  <div class="mb-3 text-xs font-bold tracking-widest text-gray-400 uppercase">
                    Roadmap
                  </div>
                  <div class="space-y-2">
                    <div class="h-2.5 rounded-full bg-gray-200"></div>
                    <div class="h-2.5 w-4/5 rounded-full bg-gray-200"></div>
                    <div class="h-2.5 w-3/5 rounded-full bg-gray-100"></div>
                  </div>
                </div>
                <div class="grid grid-cols-2 gap-3">
                  <div class="rounded-lg border-2 border-amber-300 bg-amber-50 p-3">
                    <div class="mb-2 text-xs font-bold tracking-wide text-amber-600 uppercase">
                      In Progress
                    </div>
                    <div class="space-y-1.5">
                      <div class="h-2 rounded bg-amber-200"></div>
                      <div class="h-2 w-3/4 rounded bg-amber-100"></div>
                    </div>
                  </div>
                  <div class="rounded-lg border border-gray-200 bg-gray-50 p-3">
                    <div class="mb-2 text-xs font-bold tracking-wide text-gray-400 uppercase">
                      Backlog
                    </div>
                    <div class="space-y-1.5">
                      <div class="h-2 rounded bg-gray-200"></div>
                      <div class="h-2 w-2/3 rounded bg-gray-100"></div>
                    </div>
                  </div>
                </div>
                <div class="rounded-lg border border-gray-200 p-3">
                  <div class="mb-2 text-xs font-bold tracking-wide text-gray-400 uppercase">
                    Sprint velocity
                  </div>
                  <div class="flex items-end gap-1.5">
                    <div class="h-6 w-5 rounded-sm bg-gray-200"></div>
                    <div class="h-10 w-5 rounded-sm bg-gray-300"></div>
                    <div class="h-8 w-5 rounded-sm bg-gray-200"></div>
                    <div class="h-12 w-5 rounded-sm bg-amber-400"></div>
                    <div class="h-10 w-5 rounded-sm bg-gray-200"></div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Right — Content -->
          <div class="space-y-6">
            <span class="text-xs font-black tracking-widest text-amber-500 uppercase">02</span>
            <h2 class="text-5xl leading-none font-black text-gray-900 lg:text-6xl">
              Product &
              <br />
              Project
              <br />
              Management
            </h2>
            <p class="text-lg leading-relaxed text-gray-600">
              I lead products from idea to launch — defining vision, planning the roadmap, and
              keeping cross-functional teams aligned through delivery. I've successfully shipped 4+
              projects on time, translating customer needs into actionable development plans with
              measurable results.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- 03 — Business IT Consultancy -->
    <section
      ref="section3"
      class="scroll-section translate-y-20 bg-black px-6 py-20 opacity-0 transition-all duration-1000 ease-out"
    >
      <div class="mx-auto max-w-6xl">
        <div class="grid items-center gap-16 lg:grid-cols-2">
          <!-- Left — Content -->
          <div class="space-y-6">
            <span class="text-xs font-black tracking-widest text-amber-400 uppercase">03</span>
            <h2 class="text-5xl leading-none font-black text-white lg:text-6xl">
              Business IT
              <br />
              Consultancy
            </h2>
            <p class="text-lg leading-relaxed text-gray-400">
              I help businesses use IT to work smarter — by understanding their processes, finding
              the right places to optimize, and delivering solutions that fit how they actually
              operate.
            </p>
            <p class="text-lg leading-relaxed text-gray-400">
              I start by listening — to users, to operators, to stakeholders. Then I map the
              workflows, look for friction, and design IT solutions that fit cleanly into how the
              business already runs. Good consultancy isn't about adding more tools; it's about
              making sure the tools already in place are doing the right work.
            </p>
          </div>

          <!-- Right — Dashboard mockup -->
          <div class="relative">
            <div class="-rotate-1 transform rounded-xl bg-white/5 p-6 ring-1 ring-white/10">
              <div class="space-y-4">
                <div class="grid grid-cols-2 gap-3">
                  <div class="rounded-lg border border-blue-400/30 bg-blue-900/30 p-4">
                    <div class="mb-3 text-xs font-bold tracking-wide text-blue-400 uppercase">
                      Analytics
                    </div>
                    <div class="space-y-2">
                      <div class="h-2 rounded bg-blue-400/40"></div>
                      <div class="h-2 w-3/4 rounded bg-blue-400/20"></div>
                    </div>
                  </div>
                  <div class="rounded-lg border border-amber-400/30 bg-amber-900/20 p-4">
                    <div class="mb-3 text-xs font-bold tracking-wide text-amber-400 uppercase">
                      Status
                    </div>
                    <div class="mt-1 flex items-end gap-1">
                      <div class="h-4 w-3 rounded-sm bg-amber-400/40"></div>
                      <div class="h-7 w-3 rounded-sm bg-amber-400/60"></div>
                      <div class="h-5 w-3 rounded-sm bg-amber-400/40"></div>
                      <div class="h-8 w-3 rounded-sm bg-amber-400"></div>
                    </div>
                  </div>
                </div>
                <div class="grid grid-cols-3 gap-2">
                  <div class="rounded-lg border border-white/10 bg-white/5 p-3">
                    <div class="mb-1 text-xs text-gray-500">Orders</div>
                    <div class="text-sm font-bold text-white">2,481</div>
                  </div>
                  <div class="rounded-lg border border-white/10 bg-white/5 p-3">
                    <div class="mb-1 text-xs text-gray-500">Ships</div>
                    <div class="text-sm font-bold text-white">147</div>
                  </div>
                  <div class="rounded-lg border border-white/10 bg-white/5 p-3">
                    <div class="mb-1 text-xs text-gray-500">SLA</div>
                    <div class="text-sm font-bold text-amber-400">98%</div>
                  </div>
                </div>
              </div>
            </div>
            <div
              class="pointer-events-none absolute -top-6 -left-6 h-40 w-40 rounded-full bg-amber-400/10 blur-3xl"
            ></div>
          </div>
        </div>
      </div>
    </section>

    <AppCallToAction />
  </div>
</template>

<script setup>
  import { onMounted, onUnmounted } from 'vue'

  let observer = null

  onMounted(() => {
    observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            entry.target.classList.add('opacity-100')
            entry.target.classList.remove('opacity-0', 'translate-y-20')

            const animateElements = entry.target.querySelectorAll('.animate-on-scroll')
            animateElements.forEach((el, index) => {
              setTimeout(() => {
                el.classList.add('opacity-100', 'translate-y-0')
                el.classList.remove('opacity-0', 'translate-y-10')
              }, index * 200)
            })
          }
        })
      },
      {
        threshold: 0.1,
        rootMargin: '0px 0px -100px 0px',
      },
    )

    const scrollSections = document.querySelectorAll('.scroll-section')
    scrollSections.forEach((section) => {
      observer.observe(section)
    })

    document.querySelectorAll('a[href^="#"]').forEach((anchor) => {
      anchor.addEventListener('click', function (e) {
        e.preventDefault()
        const target = document.querySelector(this.getAttribute('href'))
        if (target) {
          target.scrollIntoView({ behavior: 'smooth', block: 'start' })
        }
      })
    })
  })

  onUnmounted(() => {
    if (observer) {
      observer.disconnect()
    }
  })
</script>

<style scoped>
  @keyframes fadeIn {
    from {
      opacity: 0;
      transform: translateY(30px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  .animate-fade-in {
    animation: fadeIn 1s ease-out;
  }

  .animate-fade-in-delay {
    animation: fadeIn 1s ease-out 0.3s both;
  }
</style>
