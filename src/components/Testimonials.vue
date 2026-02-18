<template>
  <section id="testimoni" class="px-6 md:px-16 py-24">
    <div class="max-w-7xl mx-auto">
      <div class="divider-gold mb-24"></div>

      <div class="text-center mb-14">
        <div class="section-tag mx-auto mb-4">Testimoni</div>
        <h2 class="font-bold mb-4" style="font-family:'Playfair Display',serif; font-size:clamp(2rem,5vw,3rem)">
          Ribuan Pelanggan<br><span class="gradient-text">Percaya Kami</span>
        </h2>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-5">
        <div v-for="t in testimonials" :key="t.name"
             class="testimonial-card glass gold-border rounded-2xl p-6">
          <div class="flex mb-4">
            <span v-for="n in 5" :key="n" style="color:#fbbf24; font-size:0.875rem">★</span>
          </div>
          <p class="text-sm leading-relaxed mb-5" style="color:rgba(255,255,255,0.6)">"{{ t.text }}"</p>
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-full flex items-center justify-center font-bold text-sm flex-shrink-0"
                 style="background:linear-gradient(135deg,#fbbf24,#d97706); color:#0a0f1e">
              {{ t.name.charAt(0) }}
            </div>
            <div>
              <div class="font-semibold text-sm">{{ t.name }}</div>
              <div class="text-xs" style="color:rgba(255,255,255,0.3)">{{ t.role }}</div>
            </div>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
const testimonials = [
  { name:'Gunawan',      role:'Travel AlFatih',         text:'Tukar Dollar aja ke Unovalas, cukup duduk manis di rumah, uangnya diantar dan kursnya kompetitif.' },
  { name:'Samsudin',     role:'Event Organizer',         text:'Sering tukar riyal di Unovalas untuk tour group, rate bisa nego. Staff ramah dan profesional.' },
  { name:'Radityo',      role:'Pembina Tour',            text:'Kursnya selalu kompetitif. Stafnya ramah dan profesional. Sangat merekomendasikan!' },
  { name:'Lisa Yulianti',role:'Koperasi Magnet Rezeki',  text:'Pelayanan sangat baik, responnya cepat. Sudah langganan bertahun-tahun.' },
]
</script>
