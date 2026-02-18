<template>
  <div>
    <!-- Topbar -->
    <div class="bg-[#0d1526] border-b border-white/5 py-2 px-4 text-xs text-white/40 flex justify-between items-center">
      <span>📍 Rukan Graha Depok Mas Blok A11, Jl. Arif Rahman Hakim No.3, Depok</span>
      <div class="hidden md:flex gap-4">
        <a href="mailto:admin@unovalas.com" class="hover:text-yellow-400 transition-colors">admin@unovalas.com</a>
        <a href="tel:+628880117023" class="hover:text-yellow-400 transition-colors">+62 888 0117 2023</a>
      </div>
    </div>

    <!-- Navbar -->
    <nav class="sticky top-0 z-50 glass border-b border-white/5 px-6 md:px-16 py-4 flex justify-between items-center">
      <div class="flex items-center gap-2">
        <img src="/public/images/uno-valas-white.png" alt="logo-uno-valas" class="w-20 h-full">
      </div>

      <div class="hidden md:flex items-center gap-8">
        <a href="#rates"     class="nav-link text-sm">Kurs Hari Ini</a>
        <a href="#layanan"   class="nav-link text-sm">Layanan</a>
        <a href="#keunggulan" class="nav-link text-sm">Keunggulan</a>
        <a href="#testimoni" class="nav-link text-sm">Testimoni</a>
      </div>

      <a href="https://api.whatsapp.com/send/?phone=6288801172023" target="_blank"
         class="btn-primary px-5 py-2.5 rounded-xl text-sm gap-2">
        <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
          <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/>
          <path d="M12 0C5.373 0 0 5.373 0 12c0 2.127.558 4.126 1.533 5.858L.057 23.547a.5.5 0 00.609.61l5.772-1.461A11.93 11.93 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.9a9.85 9.85 0 01-5.031-1.38l-.362-.215-3.747.949.978-3.649-.236-.374A9.86 9.86 0 012.1 12C2.1 6.53 6.53 2.1 12 2.1c5.47 0 9.9 4.43 9.9 9.9 0 5.47-4.43 9.9-9.9 9.9z"/>
        </svg>
        Hubungi Kami
      </a>
    </nav>
  </div>
</template>
