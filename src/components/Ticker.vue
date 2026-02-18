<template>
  <div class="border-y py-2.5 ticker-wrap" style="background:rgba(245,158,11,0.07); border-color:rgba(245,158,11,0.1)">
    <div class="ticker-inner text-sm font-medium" style="color:rgba(251,191,36,0.8)">
      <span v-for="(r, i) in doubled" :key="i" class="inline-flex items-center gap-3 mr-10">
        <span style="color:rgba(255,255,255,0.4)">{{ r.flag }}</span>
        <span class="font-semibold" style="color:rgba(255,255,255,0.8)">{{ r.code }}</span>
        <span class="text-xs" style="color:rgba(255,255,255,0.4)">Beli</span>
        <span style="color:#fbbf24">{{ formatRate(r.buy) }}</span>
        <span class="text-xs" style="color:rgba(255,255,255,0.4)">Jual</span>
        <span style="color:rgba(255,255,255,0.7)">{{ formatRate(r.sell) }}</span>
        <span style="color:rgba(255,255,255,0.1)" class="ml-4">|</span>
      </span>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  rates: { type: Array, required: true }
})

const doubled = computed(() => [...props.rates, ...props.rates])

const formatRate = (n) =>
  n >= 1000 ? n.toLocaleString('id-ID', { minimumFractionDigits: 2 }) : n.toString()
</script>
