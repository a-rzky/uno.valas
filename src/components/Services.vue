<template>
  <section id="layanan" class="px-6 md:px-16 py-24 relative overflow-hidden">
    <div class="hero-glow" style="left:50%; top:50%; transform:translate(-50%,-50%); opacity:0.5"></div>
    <div class="max-w-7xl mx-auto relative z-10">
      <div class="divider-gold mb-24"></div>

      <div class="grid md:grid-cols-2 gap-16 items-center">
        <!-- Left copy -->
        <div>
          <div class="section-tag mb-6">Layanan Kami</div>
          <h2 class="font-bold mb-6" style="font-family:'Playfair Display',serif; font-size:clamp(2rem,5vw,3rem)">
            Antar Jemput<br>
            <span class="gradient-text">Gratis</span> ke Seluruh<br>
            Indonesia
          </h2>
          <p class="leading-relaxed mb-8" style="color:rgba(255,255,255,0.5)">
            Nikmati kemudahan penukaran valas dari kenyamanan rumah Anda. Tim kami siap mengantarkan mata uang asing langsung ke depan pintu Anda — tanpa biaya tambahan.
          </p>

          <div class="space-y-4">
            <div v-for="item in layanan" :key="item" class="flex items-center gap-3 text-sm" style="color:rgba(255,255,255,0.6)">
              <div class="w-5 h-5 rounded-full flex items-center justify-center flex-shrink-0" style="background:rgba(245,158,11,0.2)">
                <svg class="w-3 h-3" style="color:#fbbf24" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                </svg>
              </div>
              {{ item }}
            </div>
          </div>

          <a href="https://api.whatsapp.com/send/?phone=6288801172023" target="_blank"
             class="btn-primary mt-10 px-7 py-3.5 rounded-xl text-base gap-2">
            Pesan via WhatsApp
            <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
              <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413z"/>
            </svg>
          </a>
        </div>

        <!-- Right cards -->
        <div class="grid grid-cols-2 gap-4">
          <div v-for="(card, i) in cards" :key="i"
               class="glass-gold rounded-2xl p-6"
               :style="i === 1 ? 'margin-top:2rem' : i === 3 ? 'margin-top:-2rem' : ''">
            <div class="text-3xl mb-4">{{ card.icon }}</div>
            <h4 class="font-semibold mb-2">{{ card.title }}</h4>
            <p class="text-xs leading-relaxed" style="color:rgba(255,255,255,0.4)">{{ card.desc }}</p>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
const layanan = [
  'Rate terbaik di pasar valas',
  'Layanan transaksi online seluruh Indonesia',
  'Layanan antar Gratis ke lokasi Anda',
  'Layanan pickup Gratis dari lokasi Anda',
  'Keamanan dan kerahasiaan transaksi terjamin',
  'Tanpa minimum dan maksimum transaksi',
  'Berbagai mata uang tersedia',
  'Support multiple payment method',
]

const cards = [
  { icon:'🚗', title:'Antar Gratis',    desc:'Valas diantar langsung ke rumah atau kantor Anda tanpa biaya tambahan.' },
  { icon:'📲', title:'Order Online',    desc:'Pesan melalui WhatsApp dengan mudah dan cepat kapan saja.' },
  { icon:'🔐', title:'Transaksi Aman',  desc:'Setiap transaksi dijamin keamanan dan kerahasiaannya.' },
  { icon:'🤝', title:'Tanpa Batas',     desc:'Tidak ada minimum atau maksimum jumlah penukaran.' },
]
</script>
