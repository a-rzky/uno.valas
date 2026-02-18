<template>
  <section id="keunggulan" class="px-6 md:px-16 py-24">
    <div class="max-w-7xl mx-auto">
      <div class="divider-gold mb-24"></div>

      <div class="text-center mb-14">
        <div class="section-tag mx-auto mb-4">Mengapa Unovalas</div>
        <h2 class="font-bold mb-4" style="font-family:'Playfair Display',serif; font-size:clamp(2rem,5vw,3rem)">
          Keunggulan <span class="gradient-text">Layanan</span>
        </h2>
        <p class="max-w-md mx-auto" style="color:rgba(255,255,255,0.4)">
          Kami buka setiap hari dan melayani hampir semua mata uang dunia dengan standar pelayanan premium.
        </p>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-5">
        <div v-for="f in features" :key="f.tag"
             class="card-feature glass gold-border rounded-2xl p-6 group cursor-default">
          <div class="w-12 h-12 rounded-xl flex items-center justify-center mb-5 text-2xl transition-colors group-hover:bg-yellow-500/20"
               style="background:rgba(245,158,11,0.1)">
            {{ f.icon }}
          </div>
          <div class="text-xs font-bold tracking-widest uppercase mb-2" style="color:#fbbf24">{{ f.tag }}</div>
          <h3 class="font-semibold text-lg mb-2">{{ f.title }}</h3>
          <p class="text-sm leading-relaxed" style="color:rgba(255,255,255,0.4)">{{ f.desc }}</p>
        </div>
      </div>

      <!-- Stats -->
      <div class="grid grid-cols-2 md:grid-cols-4 gap-5 mt-12">
        <div v-for="s in stats" :key="s.label" class="glass-gold rounded-2xl p-6 text-center">
          <div class="gradient-text font-bold" style="font-family:'Playfair Display',serif; font-size:clamp(2rem,5vw,3.5rem); line-height:1">
            {{ s.value }}
          </div>
          <div class="text-sm mt-2" style="color:rgba(255,255,255,0.4)">{{ s.label }}</div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
const features = [
  { icon:'⚡', tag:'CEPAT',       title:'Proses Cepat',      desc:'SDM berkualitas memastikan proses transaksi selesai dengan cepat dan efisien.' },
  { icon:'📊', tag:'KOMPETITIF',  title:'Kurs Terbaik',      desc:'Kurs kompetitif menjadikan Unovalas pilihan para pebisnis dan perbankan.' },
  { icon:'🏦', tag:'ONLINE',      title:'Transfer Bank',     desc:'Terima pembayaran via online bank transfer untuk kemudahan dan kecepatan.' },
  { icon:'🔄', tag:'UPDATE',      title:'Kurs Real-time',    desc:'Nilai tukar diperbarui setiap hari agar Anda selalu mendapat informasi terkini.' },
]

const stats = [
  { value:'15+',  label:'Tahun Berpengalaman' },
  { value:'100+', label:'Order Per Hari' },
  { value:'15+',  label:'Mata Uang Tersedia' },
  { value:'24/7', label:'Customer Support' },
]
</script>
