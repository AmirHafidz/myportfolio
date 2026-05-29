<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const navLinks = [
  { label: 'Home', href: '#home' },
  { label: 'About', href: '#about' },
  { label: 'Experience', href: '#experience' },
  { label: 'Projects', href: '#projects' },
  { label: 'Contact', href: '#contact' },
]

const sectionIds = navLinks.map((link) => link.href.slice(1))

const menuOpen = ref(false)
const activeSection = ref('home')

function closeMenu() {
  menuOpen.value = false
}

function isActive(href) {
  return activeSection.value === href.slice(1)
}

function linkClass(href) {
  return [
    'inline-block rounded-full px-4 py-2 text-sm font-medium transition',
    isActive(href)
      ? 'bg-brand text-brand-pale ring-1 ring-brand-light/40'
      : 'text-brand-pale/75 hover:bg-brand/40 hover:text-brand-pale',
  ]
}

function updateActiveSection() {
  const scrollPosition = window.scrollY + 120

  let current = sectionIds[0]
  for (const id of sectionIds) {
    const section = document.getElementById(id)
    if (section && section.offsetTop <= scrollPosition) {
      current = id
    }
  }
  activeSection.value = current
}

onMounted(() => {
  updateActiveSection()
  window.addEventListener('scroll', updateActiveSection, { passive: true })
  window.addEventListener('resize', updateActiveSection, { passive: true })
})

onUnmounted(() => {
  window.removeEventListener('scroll', updateActiveSection)
  window.removeEventListener('resize', updateActiveSection)
})
</script>

<template>
  <header class="fixed inset-x-0 top-0 z-50 border-b border-brand/30 bg-brand-dark/80 backdrop-blur-md">
    <nav class="mx-auto flex max-w-6xl items-center justify-between px-6 py-4">
      <a href="#home" class="flex items-center gap-3" @click="closeMenu">
        <img
          src="/icons/logo_small.png"
          alt="Amir Hafidz"
          class="h-9 w-9 rounded-full border border-brand/40 bg-brand-deeper object-cover"
        />
        <span class="text-base font-semibold tracking-tight text-brand-pale transition hover:text-brand-light">
          Amir Hafidz
        </span>
      </a>

      <ul class="hidden items-center gap-1 md:flex">
        <li v-for="link in navLinks" :key="link.href">
          <a
            :href="link.href"
            :class="linkClass(link.href)"
            :aria-current="isActive(link.href) ? 'page' : undefined"
          >
            {{ link.label }}
          </a>
        </li>
      </ul>

      <div class="hidden items-center gap-4 md:flex">
        <button
          type="button"
          class="inline-flex h-10 w-10 items-center justify-center rounded-full border border-brand/40 bg-brand-dark/40 text-brand-pale transition hover:border-brand-light/60"
          aria-label="Toggle theme"
          disabled
        >
          <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M12 3v2m0 14v2m9-9h-2M5 12H3m15.364-6.364-1.414 1.414M7.05 16.95l-1.414 1.414m0-11.314L7.05 7.05m10.9 10.9 1.414 1.414"
            />
          </svg>
        </button>

        <a
          href="https://github.com/AmirHafidz"
          target="_blank"
          rel="noreferrer"
          class="inline-flex h-10 w-10 items-center justify-center rounded-full border border-brand/40 bg-brand-dark/40 text-brand-pale transition hover:border-brand-light/60"
          aria-label="GitHub"
        >
          <svg class="h-5 w-5" viewBox="0 0 24 24" fill="currentColor">
            <path
              d="M12 2C6.477 2 2 6.563 2 12.19c0 4.5 2.865 8.313 6.839 9.66.5.095.682-.222.682-.49 0-.24-.008-.876-.013-1.72-2.782.623-3.369-1.37-3.369-1.37-.454-1.177-1.11-1.49-1.11-1.49-.908-.636.069-.623.069-.623 1.004.073 1.532 1.055 1.532 1.055.892 1.563 2.341 1.112 2.91.85.09-.66.35-1.112.636-1.367-2.22-.262-4.555-1.143-4.555-5.09 0-1.124.39-2.043 1.03-2.762-.104-.263-.447-1.321.098-2.754 0 0 .84-.276 2.75 1.056A9.3 9.3 0 0 1 12 6.854a9.3 9.3 0 0 1 2.507.348c1.909-1.332 2.748-1.056 2.748-1.056.546 1.433.203 2.491.1 2.754.64.719 1.028 1.638 1.028 2.762 0 3.957-2.338 4.825-4.566 5.081.359.318.678.944.678 1.903 0 1.374-.012 2.48-.012 2.816 0 .27.18.59.688.49C19.137 20.498 22 16.69 22 12.19 22 6.563 17.523 2 12 2Z"
            />
          </svg>
        </a>

        <a
          href="#contact"
          class="rounded-full border border-brand/40 bg-brand-dark/40 px-5 py-2.5 text-sm font-semibold text-brand-pale backdrop-blur transition hover:border-brand-light/60"
        >
          Contact
        </a>
      </div>

      <button
        type="button"
        class="inline-flex items-center justify-center rounded-lg p-2 text-brand-pale/75 transition hover:bg-brand/40 hover:text-brand-pale md:hidden"
        :aria-expanded="menuOpen"
        aria-label="Toggle navigation menu"
        @click="menuOpen = !menuOpen"
      >
        <svg v-if="!menuOpen" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
        </svg>
        <svg v-else class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </nav>

    <div
      v-show="menuOpen"
      class="border-t border-brand/30 bg-brand-dark px-6 py-4 md:hidden"
    >
      <ul class="flex flex-col gap-2">
        <li v-for="link in navLinks" :key="link.href">
          <a
            :href="link.href"
            :class="linkClass(link.href)"
            :aria-current="isActive(link.href) ? 'page' : undefined"
            @click="closeMenu"
          >
            {{ link.label }}
          </a>
        </li>
        <li>
          <a
            href="#contact"
            class="inline-block rounded-full bg-brand px-5 py-2.5 text-sm font-semibold text-brand-pale transition hover:bg-brand-light"
            @click="closeMenu"
          >
            Contact
          </a>
        </li>
      </ul>
    </div>
  </header>
</template>
