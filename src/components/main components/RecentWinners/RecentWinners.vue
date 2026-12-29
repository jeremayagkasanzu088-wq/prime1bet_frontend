<template>
  <section class="w-full overflow-hidden border-y border-[#D8EAF2] bg-gradient-to-r from-[#E8F6FC] via-white to-[#E8F6FC] py-3">
    <div class="mx-auto max-w-screen-xl">
      <div class="mb-2 flex items-center justify-between px-3 sm:px-4">
        <div class="flex min-w-0 items-center gap-2.5">
          <span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-xl bg-[#173247] text-[#35B8EA] shadow-sm">
            <TrophyIcon class="h-4 w-4" />
          </span>
          <div class="min-w-0">
            <h2 class="truncate text-sm font-bold text-[#173247]">Recent Winners</h2>
            <p class="text-[10px] font-medium text-[#64748B]">Celebrating winning moments</p>
          </div>
        </div>
        <span class="ml-2 inline-flex shrink-0 items-center gap-1.5 rounded-full border border-[#B8E3F3] bg-white/80 px-2.5 py-1 text-[9px] font-bold uppercase tracking-wide text-[#0878B5]">
          <span class="h-1.5 w-1.5 rounded-full bg-[#168FC4]" />
          Winners
        </span>
      </div>

      <div 
        ref="scrollContainer"
        class="functionality-scroll scrollbar-hide -mx-3 flex select-none gap-2.5 overflow-x-auto px-3 pb-1 sm:-mx-4 sm:px-4"
        @mouseenter="pauseAutoScroll"
        @mouseleave="resumeAutoScroll"
        @touchstart="pauseAutoScroll"
        @touchend="resumeAutoScroll"
      >
        <div
          v-for="(winner, i) in duplicatedWinners"
          :key="i"
          class="flex min-h-[72px] w-[270px] shrink-0 items-center gap-3 overflow-hidden rounded-2xl border border-[#D8EAF2] bg-white px-3 py-2.5 shadow-[0_8px_24px_-20px_rgba(8,76,111,0.5)] transition-colors duration-200 hover:border-[#9BD6EB] sm:w-[290px]"
        >
          <span class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full border border-[#B8E3F3] bg-[#E8F6FC] text-xs font-bold text-[#0878B5]">
            {{ getWinnerInitials(i) }}
          </span>
          <div class="min-w-0 flex-1">
            <p class="truncate text-xs font-bold text-[#173247]">{{ getMaskedPhone(i) }}</p>
            <p class="mt-1 truncate text-[10px] font-medium text-[#64748B]">
              {{ getWinnerBet(i) }} <span aria-hidden="true">·</span> {{ getWinnerTime(i) }}
            </p>
          </div>
          <div class="flex shrink-0 flex-col items-end gap-1">
            <span class="flex h-7 w-7 items-center justify-center rounded-full bg-[#E8F6FC] text-[#168FC4]">
              <TrophyIcon class="h-3.5 w-3.5" />
            </span>
            <p class="whitespace-nowrap text-[11px] font-extrabold tabular-nums text-[#0878B5]">+{{ getWinnerAmount(i) }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, nextTick } from 'vue'
import { TrophyIcon } from '@heroicons/vue/24/solid'



const props = defineProps({
  winners: {
    type: Array,
    required: true,
    default: () => []
  },
  scrollSpeed: {
    type: Number,
    default: 0.6 
  }
})

const scrollContainer = ref(null)
let animationId = null
let isPaused = false
let currentScrollX = 0 

const duplicatedWinners = computed(() => {
  if (!props.winners.length) return []
  return [...props.winners, ...props.winners, ...props.winners]
})

const getRankIndex = (index) => props.winners.length ? index % props.winners.length : 0

const getRankDisplay = (index) => {
  const i = getRankIndex(index)
  if (i < 3) return ['🥇', '🥈', '🥉'][i]
  return i + 1
}

const getWinnerColor = (index) => props.winners[getRankIndex(index)]?.avatarColor || '#1e1e1e'
const getWinnerInitials = (index) => props.winners[getRankIndex(index)]?.initials || ''
const getWinnerName = (index) => props.winners[getRankIndex(index)]?.name || ''
const getWinnerBet = (index) => props.winners[getRankIndex(index)]?.bet || ''
const getWinnerSport = (index) => props.winners[getRankIndex(index)]?.sport || ''
const getWinnerAmount = (index) => props.winners[getRankIndex(index)]?.amount || ''
const getWinnerTime = (index) => props.winners[getRankIndex(index)]?.time || ''

// Function to mask phone number
const getMaskedPhone = (index) => {
  const phone = props.winners[getRankIndex(index)]?.phone || ''
  if (!phone) return 'Unknown'
  
  // Format: +255 677 453 xxx
  // Remove all spaces and non-digits
  const clean = phone.replace(/\D/g, '')
  
  if (clean.length === 12) {
    // +255 677 453 123
    return `+${clean.slice(0, 3)} ${clean.slice(3, 6)} ${clean.slice(6, 9)} ${clean.slice(9, 10)}xx`
  } else if (clean.length === 10) {
    // 677 453 123
    return `${clean.slice(0, 3)} ${clean.slice(3, 6)} ${clean.slice(6, 7)}xx`
  } else if (clean.length === 9) {
    // 677 45 3123
    return `${clean.slice(0, 3)} ${clean.slice(3, 5)} ${clean.slice(5, 6)}xx`
  } else {
    // Show partial
    const visible = Math.min(clean.length - 2, 6)
    const masked = clean.slice(0, visible) + 'xx'
    return masked
  }
}

const startAutoScroll = () => {
  if (!scrollContainer.value || props.winners.length === 0) return

  const container = scrollContainer.value
  
  const scroll = () => {
    if (isPaused) {
      animationId = requestAnimationFrame(scroll)
      return
    }

    const oneThirdScrollWidth = container.scrollWidth / 3

    currentScrollX += props.scrollSpeed

    if (currentScrollX >= oneThirdScrollWidth) {
      currentScrollX -= oneThirdScrollWidth
    }

    container.scrollLeft = currentScrollX
    animationId = requestAnimationFrame(scroll)
  }
  
  animationId = requestAnimationFrame(scroll)
}

const pauseAutoScroll = () => {
  isPaused = true
}

const resumeAutoScroll = () => {
  if (scrollContainer.value) {
    currentScrollX = scrollContainer.value.scrollLeft
  }
  isPaused = false
}

onMounted(async () => {
  await nextTick()

  if (props.winners.length > 0) {
    startAutoScroll()
  }
})

onUnmounted(() => {
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
})

defineExpose({
  pauseAutoScroll,
  resumeAutoScroll
})
</script>

<style scoped>
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
.scrollbar-hide::-webkit-scrollbar {
  display: none;
}
.functionality-scroll {
  scroll-behavior: auto !important; 
}
</style>