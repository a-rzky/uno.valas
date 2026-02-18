<template>
  <section class="relative min-h-screen flex flex-col justify-center px-6 md:px-16 pt-10 overflow-hidden">
    <!-- BG effects -->
    <div class="hero-glow" style="top:0; right:0; opacity:0.8"></div>
    <div class="hero-glow" style="bottom:0; left:0; opacity:0.4"></div>
    <div class="absolute inset-0 opacity-5" style="background-image:linear-gradient(rgba(255,255,255,.05) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,.05) 1px,transparent 1px);background-size:60px 60px"></div>

    <div class="relative z-10 max-w-7xl mx-auto w-full grid md:grid-cols-2 gap-16 items-center py-20">

      <!-- Left copy -->
      <div>
        <div class="section-tag mb-6">
          <span class="w-2 h-2 rounded-full animate-pulse" style="background:#fbbf24"></span>
          Kurs Live · Update Setiap Hari
        </div>

        <h1 class="font-bold leading-tight mb-6" style="font-family:'Playfair Display',serif; font-size:clamp(2.8rem,6vw,4.5rem)">
          Tukar Valas<br>
          <span class="gradient-text">Tanpa Batas,</span><br>
          Nilai Terbaik.
        </h1>

        <p class="text-lg leading-relaxed mb-10 max-w-md" style="color:rgba(255,255,255,0.5)">
          Penukaran uang asing terpercaya dengan kurs kompetitif, layanan antar-jemput gratis, dan transaksi aman seluruh Indonesia.
        </p>

        <div class="flex flex-wrap gap-4">
          <a href="https://api.whatsapp.com/send/?phone=6288801172023" target="_blank"
             class="btn-primary px-7 py-3.5 rounded-xl text-base gap-2">
            Mulai Penukaran
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 8l4 4m0 0l-4 4m4-4H3"/>
            </svg>
          </a>
          <a href="#rates" class="glass px-7 py-3.5 rounded-xl text-base font-medium transition-all"
             style="color:rgba(255,255,255,0.7)">
            Lihat Kurs
          </a>
        </div>

        <!-- Badges -->
        <div class="flex gap-8 mt-12">
          <div v-for="b in badges" :key="b.label" class="text-center">
            <div class="font-bold" style="font-family:'Playfair Display',serif; font-size:1.75rem; color:#fbbf24">{{ b.value }}</div>
            <div class="text-xs mt-1" style="color:rgba(255,255,255,0.4)">{{ b.label }}</div>
          </div>
        </div>
      </div>

      <!-- Right: Rate Card + Calculator -->
      <div class="glass-gold rounded-3xl p-6 md:p-8">
        <div class="flex justify-between items-center mb-6">
          <div>
            <h3 class="font-semibold">Kurs Hari Ini</h3>
            <p class="text-xs mt-0.5" style="color:rgba(255,255,255,0.4)">{{ lastUpdate }}</p>
          </div>
          <div class="glass flex items-center gap-2 px-3 py-1.5 rounded-full text-xs" style="color:#fbbf24">
            <span class="w-1.5 h-1.5 rounded-full animate-pulse" style="background:#fbbf24"></span>
            Live
          </div>
        </div>

        <!-- Calculator -->
        <div class="glass rounded-2xl p-4 mb-4">
          <div class="text-xs mb-2" style="color:rgba(255,255,255,0.4)">Kalkulator Cepat</div>
          <div class="flex gap-3 items-center">
            <div class="flex-1">
              <div class="text-xs mb-1" style="color:rgba(255,255,255,0.3)">Jumlah</div>
              <input v-model.number="amount" type="number" min="1"
                class="w-full bg-transparent text-white text-lg font-semibold outline-none"
                placeholder="100" />
            </div>
            <div style="color:rgba(255,255,255,0.2)">→</div>
            <div class="flex-1">
              <div class="text-xs mb-1" style="color:rgba(255,255,255,0.3)">Mata Uang</div>
              <select v-model="selectedCode" class="w-full bg-transparent text-lg font-semibold outline-none cursor-pointer"
                style="color:#fbbf24; background:#0a0f1e">
                <option v-for="r in rates" :key="r.code" :value="r.code">{{ r.flag }} {{ r.code }}</option>
              </select>
            </div>
          </div>
          <div class="divider-gold my-3"></div>
          <div class="flex justify-between text-sm">
            <span style="color:rgba(255,255,255,0.4)">≈ Beli</span>
            <span class="font-semibold">Rp {{ formatIDR(convertedBuy) }}</span>
          </div>
          <div class="flex justify-between text-sm mt-1">
            <span style="color:rgba(255,255,255,0.4)">≈ Jual</span>
            <span class="font-semibold" style="color:#fbbf24">Rp {{ formatIDR(convertedSell) }}</span>
          </div>
        </div>

        <!-- Top rates list -->
        <div class="space-y-1">
          <div v-for="r in rates.slice(0,5)" :key="r.code"
               class="rate-row flex items-center justify-between px-3 py-2.5 rounded-xl cursor-pointer"
               @click="selectedCode = r.code">
            <div class="flex items-center gap-3">
              <span class="text-xl">{{ r.flag }}</span>
              <div>
                <div class="text-sm font-semibold">{{ r.code }}</div>
                <div class="text-xs" style="color:rgba(255,255,255,0.3)">{{ r.name }}</div>
              </div>
            </div>
            <div class="text-right">
              <div class="text-sm font-semibold" style="color:#fbbf24">{{ formatRate(r.buy) }}</div>
              <div class="text-xs" style="color:rgba(255,255,255,0.4)">{{ formatRate(r.sell) }}</div>
            </div>
          </div>
        </div>

        <a href="#rates" class="block w-full mt-4 text-center text-xs transition-colors"
           style="color:rgba(251,191,36,0.7)">Lihat Semua Kurs →</a>
      </div>

    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  rates: { type: Array, required: true },
  lastUpdate: { type: String, default: '' }
})

const amount = ref(100)
const selectedCode = ref('USD')

const selectedRate = computed(() => props.rates.find(r => r.code === selectedCode.value) || props.rates[0])
const convertedBuy  = computed(() => amount.value * selectedRate.value.buy)
const convertedSell = computed(() => amount.value * selectedRate.value.sell)

const formatRate = (n) => n >= 1000 ? n.toLocaleString('id-ID', { minimumFractionDigits: 2 }) : n.toString()
const formatIDR  = (n) => Math.round(n).toLocaleString('id-ID')

const badges = [
  { value:'15+', label:'Tahun Pengalaman' },
  { value:'100+', label:'Transaksi/Hari' },
  { value:'24/7', label:'Customer Support' },
  { value:'15+', label:'Mata Uang' },
]
</script>
