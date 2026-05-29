<script setup>
const currentYear = new Date().getFullYear()
</script>

<template>
  <footer class="border-t border-brand/30 bg-brand-dark">
    <div class="mx-auto flex max-w-6xl flex-col items-center justify-between gap-4 px-6 py-6 text-sm text-brand-pale/60 sm:flex-row">
      <a href="#home" class="transition hover:opacity-80">
        <img
          src="/icons/logo_small.png"
          alt="Amir Hafidz"
          class="h-8 w-8 rounded-full border border-brand/40 object-cover"
        />
      </a>

      <p class="text-center text-brand-pale/75">
        Designed &amp; built by Amir Hafidz
        <span class="text-brand-light" aria-hidden="true"> ✦</span>
      </p>

      <p>Malaysia {{ currentYear }}</p>
    </div>
  </footer>
</template>
