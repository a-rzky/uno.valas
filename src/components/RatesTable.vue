<template>
  <section id="rates" class="px-6 md:px-16 py-24">
    <div class="max-w-7xl mx-auto">

      <div class="text-center mb-14">
        <div class="section-tag mx-auto mb-4">Kurs Valuta Asing</div>
        <h2 class="font-bold mb-4" style="font-family:'Playfair Display',serif; font-size:clamp(2rem,5vw,3rem)">
          Kurs <span class="gradient-text">Kompetitif</span>
        </h2>
        <p class="max-w-md mx-auto" style="color:rgba(255,255,255,0.4)">
          Update otomatis setiap hari untuk memastikan Anda mendapatkan nilai terbaik
        </p>
      </div>

      <!-- Search -->
      <div class="glass rounded-2xl p-4 mb-6 flex gap-4 items-center">
        <svg class="w-5 h-5 flex-shrink-0" style="color:rgba(255,255,255,0.3)" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0"/>
        </svg>
        <input v-model="search" type="text"
          placeholder="Cari mata uang... (contoh: USD, Euro, Yen)"
          class="flex-1 bg-transparent text-white outline-none text-sm"
          style="caret-color:#fbbf24" />
        <span class="text-xs" style="color:rgba(255,255,255,0.2)">{{ filtered.length }} mata uang</span>
      </div>

      <!-- Table -->
      <div class="glass rounded-3xl overflow-hidden">
        <div class="grid grid-cols-4 px-6 py-4 text-xs font-semibold uppercase tracking-widest border-b border-white/5"
             style="color:rgba(255,255,255,0.3)">
          <div>Mata Uang</div>
          <div class="text-center">Pecahan</div>
          <div class="text-center">Beli (IDR)</div>
          <div class="text-center">Jual (IDR)</div>
        </div>

        <div v-for="r in filtered" :key="r.code + r.denom"
             class="rate-row grid grid-cols-4 px-6 py-4 border-b border-white/5 items-center">
          <div class="flex items-center gap-3">
            <span class="text-2xl">{{ r.flag }}</span>
            <div>
              <div class="font-semibold text-sm">{{ r.code }}</div>
              <div class="text-xs" style="color:rgba(255,255,255,0.3)">{{ r.name }}</div>
            </div>
          </div>
          <div class="text-center text-sm" style="color:rgba(255,255,255,0.5)">{{ r.denom || '—' }}</div>
          <div class="text-center font-semibold" style="color:#fbbf24">{{ formatRate(r.buy) }}</div>
          <div class="text-center font-semibold" style="color:rgba(255,255,255,0.7)">{{ formatRate(r.sell) }}</div>
        </div>

        <div v-if="filtered.length === 0" class="py-16 text-center" style="color:rgba(255,255,255,0.3)">
          Mata uang tidak ditemukan
        </div>

        <div class="px-6 py-3 flex justify-between text-xs" style="color:rgba(255,255,255,0.2)">
          <span>Kurs di atas adalah referensi. Hubungi kami untuk kurs terbaik.</span>
          <span>{{ lastUpdate }}</span>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  allRateRows: { type: Array, required: true },
  lastUpdate: { type: String, default: '' }
})

const search = ref('')

const filtered = computed(() => {
  if (!search.value) return props.allRateRows
  const q = search.value.toLowerCase()
  return props.allRateRows.filter(r =>
    r.code.toLowerCase().includes(q) || r.name.toLowerCase().includes(q)
  )
})

const formatRate = (n) => n >= 1000 ? n.toLocaleString('id-ID', { minimumFractionDigits: 2 }) : n.toString()
</script>
