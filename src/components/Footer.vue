<template>
  <footer class="border-t px-6 md:px-16 py-12" style="border-color:rgba(255,255,255,0.05)">
    <div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-center gap-6">

      <div class="flex items-center gap-2">
        <img src="/public/images/uno-valas-white.png" alt="logo-uno-valas" class="w-25 h-full">
      </div>

      <p class="text-sm" style="color:rgba(255,255,255,0.3)">
        © {{ year }} Unovalas Money Changer. All rights reserved.
      </p>

      <div class="flex gap-4 text-sm" style="color:rgba(255,255,255,0.3)">
        <a href="#" class="hover:text-yellow-400 transition-colors">Kebijakan Privasi</a>
        <a href="#" class="hover:text-yellow-400 transition-colors">Syarat &amp; Ketentuan</a>
      </div>

    </div>
  </footer>
</template>

<script setup>
const year = new Date().getFullYear()
</script>
