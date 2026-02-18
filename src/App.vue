<template>
  <div>
    <Navbar />
    <Ticker :rates="rates" />
    <HeroSection :rates="rates" :last-update="lastUpdate" />
    <RatesTable :all-rate-rows="allRateRows" :last-update="lastUpdate" />
    <Features />
    <Services />
    <Testimonials />
    <CtaSection />
    <FooterSection />
  </div>
</template>

<script setup>
import Navbar from './components/Navbar.vue'
import Ticker from './components/Ticker.vue'
import HeroSection from './components/HeroSection.vue'
import RatesTable from './components/RatesTable.vue'
import Features from './components/Features.vue'
import Services from './components/Services.vue'
import Testimonials from './components/Testimonials.vue'
import CtaSection from './components/CtaSection.vue'
import FooterSection from './components/Footer.vue'

const lastUpdate = 'Senin, 17 Februari 2026 · 12:16 WIB'

const rates = [
  { flag:'🇺🇸', code:'USD', name:'Dollar Amerika',   buy:16550, sell:17120 },
  { flag:'🇸🇬', code:'SGD', name:'Dolar Singapura',  buy:12920, sell:13790 },
  { flag:'🇪🇺', code:'EUR', name:'Euro',              buy:19305, sell:20650 },
  { flag:'🇬🇧', code:'GBP', name:'Pound Inggris',    buy:22120, sell:23690 },
  { flag:'🇲🇾', code:'MYR', name:'Ringgit Malaysia', buy:4170,  sell:4470  },
  { flag:'🇸🇦', code:'SAR', name:'Riyal Arab Saudi', buy:4480,  sell:4700  },
  { flag:'🇹🇭', code:'THB', name:'Baht Thailand',    buy:525,   sell:567   },
  { flag:'🇯🇵', code:'JPY', name:'Yen Jepang',       buy:108,   sell:115   },
  { flag:'🇨🇳', code:'CNY', name:'Yuan Tiongkok',    buy:2360,  sell:2535  },
  { flag:'🇰🇷', code:'KRW', name:'Won Korea',        buy:11.30, sell:12.30 },
  { flag:'🇭🇰', code:'HKD', name:'Dollar Hongkong',  buy:2090,  sell:2245  },
  { flag:'🇨🇭', code:'CHF', name:'Franc Swiss',      buy:21055, sell:22570 },
]

const allRateRows = [
  { flag:'🇺🇸', code:'USD', name:'Dollar Amerika',   denom:'1-20',   buy:16430, sell:17120 },
  { flag:'🇺🇸', code:'USD', name:'Dollar Amerika',   denom:'50-100', buy:16550, sell:17120 },
  { flag:'🇸🇬', code:'SGD', name:'Dolar Singapura',  denom:'1-20',   buy:12800, sell:13790 },
  { flag:'🇸🇬', code:'SGD', name:'Dolar Singapura',  denom:'50-100', buy:12920, sell:13790 },
  { flag:'🇲🇾', code:'MYR', name:'Ringgit Malaysia', denom:'1-20',   buy:4120,  sell:4470  },
  { flag:'🇲🇾', code:'MYR', name:'Ringgit Malaysia', denom:'50-100', buy:4170,  sell:4470  },
  { flag:'🇸🇦', code:'SAR', name:'Riyal Arab Saudi', denom:'100',    buy:4480,  sell:4700  },
  { flag:'🇸🇦', code:'SAR', name:'Riyal Arab Saudi', denom:'50',     buy:4480,  sell:4800  },
  { flag:'🇸🇦', code:'SAR', name:'Riyal Arab Saudi', denom:'5-10',   buy:4500,  sell:5000  },
  { flag:'🇪🇺', code:'EUR', name:'Euro',              denom:'',       buy:19305, sell:20650 },
  { flag:'🇬🇧', code:'GBP', name:'Pound Inggris',    denom:'',       buy:22120, sell:23690 },
  { flag:'🇹🇭', code:'THB', name:'Baht Thailand',    denom:'',       buy:525,   sell:567   },
  { flag:'🇯🇵', code:'JPY', name:'Yen Jepang',       denom:'',       buy:108,   sell:115   },
  { flag:'🇨🇳', code:'CNY', name:'Yuan Tiongkok',    denom:'',       buy:2360,  sell:2535  },
  { flag:'🇰🇷', code:'KRW', name:'Won Korea',        denom:'',       buy:11.30, sell:12.30 },
  { flag:'🇭🇰', code:'HKD', name:'Dollar Hongkong',  denom:'',       buy:2090,  sell:2245  },
  { flag:'🇨🇭', code:'CHF', name:'Franc Swiss',      denom:'',       buy:21055, sell:22570 },
]
</script>