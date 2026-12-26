<template>
  <article
    @click="$emit('click')"
    class="prime-match-card group transition-colors duration-150"
  >
    <div class="flex items-center justify-between gap-3">
      <div class="flex min-w-0 items-center gap-2">
        <span
          v-if="displayTime"
          class="truncate text-[11px] leading-none sm:text-xs"
          :class="isLive ? 'live-highlight font-bold' : 'font-medium text-gray-400'"
        >
          {{ displayTime }}
        </span>
        <span
          v-if="isHalfTime"
          class="text-[10px] font-bold uppercase tracking-wide text-[#F59E0B]"
        >
          HT
        </span>
        <span
          v-else-if="game.status === 'FINISHED'"
          class="text-[10px] font-bold uppercase tracking-wide text-gray-400"
        >
          FT
        </span>
        <span
          v-else-if="isLive"
          class="inline-flex items-center gap-1 text-[10px] font-bold uppercase tracking-wide text-[#F59E0B]"
        >
          <span class="h-1.5 w-1.5 animate-pulse rounded-full bg-[#F59E0B]" />
          Live
        </span>
      </div>

      <button
        type="button"
        class="shrink-0 rounded-md p-1 text-gray-500 transition-colors hover:bg-gray-100 hover:text-[#173247]"
        aria-label="View match details"
        @click.stop="$emit('click')"
      >
        <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M4 19V5m0 14h16" />
          <path d="m7 15 4-4 3 2 5-6" />
          <path d="M16 7h3v3" />
        </svg>
      </button>
    </div>

    <div class="mt-2 flex flex-col items-start gap-0.5">
      <div class="flex w-full min-w-0 items-center justify-between gap-2">
        <span class="min-w-0 truncate text-sm font-bold leading-tight text-gray-900 sm:text-base">
          {{ game.homeTeam }}
        </span>
        <span
          v-if="isLiveOrFinished"
          class="shrink-0 text-sm font-bold tabular-nums"
          :class="isLive ? 'live-highlight' : 'text-[#173247]'"
        >
          {{ game.currentScore?.home ?? 0 }}
        </span>
      </div>
      <div class="flex w-full min-w-0 items-center justify-between gap-2">
        <span class="min-w-0 truncate text-sm font-bold leading-tight text-gray-900 sm:text-base">
          {{ game.awayTeam }}
        </span>
        <span
          v-if="isLiveOrFinished"
          class="shrink-0 text-sm font-bold tabular-nums"
          :class="isLive ? 'live-highlight' : 'text-[#173247]'"
        >
          {{ game.currentScore?.away ?? 0 }}
        </span>
      </div>
    </div>

    <div class="mt-1 truncate text-[11px] font-medium text-gray-500">
      {{ leagueLabel }}
    </div>

    <div class="prime-odds-grid mt-2 grid grid-cols-[repeat(3,minmax(0,1fr))_auto]" @click.stop>
        <button
          v-for="outcome in outcomes"
          :key="outcome.type"
          type="button"
          class="prime-odds-button odds-btn relative flex min-h-10 min-w-0 items-center justify-between gap-1 overflow-hidden px-2 py-1 transition-colors duration-150"
          :class="[getButtonClass(outcome.type), { selected: isSelected(outcome.type) }]"
          :aria-label="oddsAriaLabel(outcome)"
          :aria-pressed="isSelected(outcome.type)"
          :disabled="!oddsValue(outcome.type) || isOddsSelectionLocked(outcome.type)"
          @click="handleOddsClick(outcome.type)"
        >
          <span class="relative z-10 text-[11px] font-medium uppercase tracking-wide">
            {{ outcome.label }}
          </span>
          <svg
            v-if="isOddsSelectionLocked(outcome.type)"
            class="relative z-10 h-3.5 w-3.5"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
          >
            <rect x="4" y="10" width="16" height="11" rx="2" />
            <path d="M8 10V7a4 4 0 0 1 8 0v3" />
          </svg>
          <span
            v-else
            class="relative z-10 text-sm font-bold tabular-nums sm:text-base"
            :class="isSelected(outcome.type) ? 'text-gray-950' : 'text-[#F59E0B]'"
          >
            {{ formatOdds(oddsValue(outcome.type)) }}
          </span>
        </button>
        <button
          type="button"
          class="prime-more-markets flex min-h-10 w-8 shrink-0 items-center justify-center rounded-lg border border-gray-200 bg-gray-100 text-gray-700 transition-colors hover:bg-gray-200"
          aria-label="View more markets"
          @click.stop="$emit('click')"
        >
          <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="m9 18 6-6-6-6" />
          </svg>
        </button>
    </div>
  </article>
</template>

<script setup>
import { computed } from 'vue'
import { useBetStore } from '../../../stores/bet/betStore.js'
import { useMinuteClock } from '../../../composables/useMinuteClock.js'

const props = defineProps({
  game: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['click'])
const currentTime = useMinuteClock()
const betStore = useBetStore()

const isLive = computed(() => props.game?.status === 'LIVE' || props.game?.live || false)
const isHalfTime = computed(() => props.game?.live_status === 'HT' || props.game?.status === 'HALF_TIME')

const isLiveOrFinished = computed(() => {
  return isLive.value || isHalfTime.value || ['HALF_TIME', 'FINISHED'].includes(props.game.status)
})

const leagueLabel = computed(() => {
  const parts = [
    props.game?.sport || 'Football',
    props.game?.country,
    props.game?.league
  ]
    .filter(Boolean)
    .flatMap((part) => String(part).split('/'))
    .map((part) => part.trim())
    .filter(Boolean)

  return [...new Set(parts)].join(' / ')
})

// ============================================
// 📅 HELPER FUNCTION KWA AJILI YA UPCOMING MATCH FORMATTING
// ============================================
function formatUpcomingTime(dateStr, timeStr) {
  if (!dateStr && !timeStr) return props.game?.time || ''

  try {
    let matchDateObj

    if (dateStr && timeStr) {
      matchDateObj = new Date(`${dateStr}T${timeStr}`)
      if (isNaN(matchDateObj.getTime())) {
        matchDateObj = new Date(`${dateStr} ${timeStr}`)
      }
    } else if (dateStr) {
      matchDateObj = new Date(dateStr)
    } else {
      return timeStr
    }

    if (isNaN(matchDateObj.getTime())) {
      return timeStr || dateStr
    }

    const timeFormatted = matchDateObj.toLocaleTimeString('en-US', {
      hour: 'numeric',
      minute: '2-digit',
      hour12: true
    }).replace(/\s(AM|PM)$/i, (_, period) => ` ${period.toLowerCase()}`)
    const dayName = matchDateObj.toLocaleDateString('en-US', { weekday: 'short' })
    const dayNum = String(matchDateObj.getDate()).padStart(2, '0')
    const monthNum = String(matchDateObj.getMonth() + 1).padStart(2, '0')

    return `${timeFormatted} ${dayName} ${dayNum}/${monthNum}`
  } catch (err) {
    return timeStr || dateStr || ''
  }
}

// ============================================
// ⏱️ REALTIME COMPUTED DAKIKA & DATE/TIME UPDATE (BOOMBET LOGIC)
// ============================================
const formatLivePeriodTime = (elapsedValue) => {
  const parts = String(elapsedValue ?? '').trim().match(/^(\d+)(?:\s*\+\s*(\d+))?/)
  if (!parts) return null

  const minute = Number(parts[1])
  const period = minute <= 45 ? '1H' : '2H'
  const displayedMinute = parts[2]
    ? `${minute}+${parts[2]}'`
    : minute >= 90 ? "90+'" : `${minute}'`

  return `${period} | ${displayedMinute}`
}

const displayTime = computed(() => {
  if (!props.game) return ''
  if (isHalfTime.value || ['HALF_TIME', 'FINISHED'].includes(props.game.status)) return ''

  if (isLive.value) {
    // Tumia dakika halisi kutoka provider (status_code) kwanza; hii inaepuka
    // kuhesabu saa mwenyewe na kupotosha dakika baada ya halftime.
    const elapsedValue = props.game.live_minute
      ?? props.game.elapsed_minute
      ?? props.game.current_minute
      ?? props.game._raw?.live_minute
      ?? props.game._raw?.elapsed_minute
    if (elapsedValue !== undefined && elapsedValue !== null) {
      return formatLivePeriodTime(elapsedValue) || 'LIVE'
    }

    // API matches: usikokotoe dakika kwa saa. Tumia dakika ya provider tu;
    // kama haipo, onyesha LIVE ili kusiwe na tofauti kati ya kurasa.
    if ((props.game.source || props.game._raw?.source) === 'FOOTBALL_API') return 'LIVE'

    if (typeof props.game.time === 'string' && props.game.time.includes("'")) {
      return formatLivePeriodTime(props.game.time) || props.game.time
    }

    if (props.game.date && props.game.time && props.game.time.includes(':')) {
      const matchStart = new Date(`${props.game.date} ${props.game.time}`)
      const wallMinutes = Math.floor((currentTime.value - matchStart.getTime()) / 60000)

      if (!Number.isNaN(wallMinutes) && wallMinutes >= 0) {
        const script = props.game.predetermined_script || {}
        const firstHalfEnd = 45 + (Number(script.extra_time_mins?.ht) || 1)
        const halftimeBreak = Number(script.halftime_break_mins) || 15
        const elapsedMinutes = wallMinutes > firstHalfEnd + halftimeBreak
          ? wallMinutes - halftimeBreak
          : Math.min(wallMinutes, firstHalfEnd)
        return formatLivePeriodTime(elapsedMinutes) || 'LIVE'
      }
    }

    return 'LIVE'
  }

  // UPCOMING MATCH DISPLAY FORMAT
  return formatUpcomingTime(props.game.date || props.game.match_date, props.game.time || props.game.match_time)
})


const outcomes = [
  { type: 'home', label: '1', name: 'Home team' },
  { type: 'draw', label: 'X', name: 'Draw' },
  { type: 'away', label: '2', name: 'Away team' }
]

const oddsValue = (type) => {
  const outcome = type === 'home' ? '1' : type === 'draw' ? 'X' : '2'
  const markets = props.game?.markets
  if (Array.isArray(markets) && markets.length > 0) {
    const market = markets.find((item) => item?.market === '1X2 | Full Time')
    const selection = market?.selections?.find((item) => item?.name === outcome)
    const value = Number(selection?.odds)
    return Number.isFinite(value) && value > 1 ? value : null
  }

  const legacyOdds = props.game?.odds
  const value = Number(
    legacyOdds?.['1X2']?.[outcome]
      ?? legacyOdds?.[outcome]
      ?? legacyOdds?.[type]
  )
  return Number.isFinite(value) && value > 1 ? value : null
}

const parseMatchMinute = (value) => {
  const minute = String(value ?? '').match(/(?:^|\|\s*)(\d+)(?:\s*\+\s*\d+)?/)
  return minute ? Number(minute[1]) : null
}

const isOddsSelectionLocked = (type) => {
  const status = props.game?.status
  if (['FINISHED', 'CANCELLED'].includes(status)) return true
  if (!['LIVE', 'HALF_TIME'].includes(status) && !props.game?.live) return false

  const reportedMinute = props.game?.elapsed_minute ?? props.game?._raw?.elapsed_minute
  const minute = parseMatchMinute(reportedMinute) ?? parseMatchMinute(displayTime.value)
  if (!Number.isFinite(minute)) return false
  if (minute >= 90) return true
  return minute >= 85 && oddsValue(type) <= 1.15
}

const formatOdds = (odds) => {
  if (odds === undefined || odds === null || isNaN(odds)) return '-'
  return parseFloat(odds).toFixed(2)
}

const oddsAriaLabel = (outcome) => isOddsSelectionLocked(outcome.type)
  ? `${outcome.name} odds locked`
  : `${outcome.name} odds ${formatOdds(oddsValue(outcome.type))}`

const isSelected = (type) => {
  const marketKey = type === 'home' ? '1' : type === 'draw' ? 'X' : '2'
  return betStore.isSelected(props.game.id, marketKey)
}

const getButtonClass = (type) => {
  const selected = isSelected(type)
  const hasOdds = oddsValue(type) !== null

  if (isOddsSelectionLocked(type)) {
    return 'bg-gray-800/70 text-gray-500 border-gray-700 cursor-not-allowed'
  }
  
  if (selected) {
    return 'selected bg-[#F59E0B] text-gray-950 shadow-lg shadow-[#F59E0B]/20 ring-1 ring-[#F59E0B]'
  }
  if (!hasOdds) {
    return 'bg-[#252830] text-gray-600 cursor-not-allowed'
  }
  return 'odds-glow bg-[#30333B] text-[#F59E0B] hover:bg-[#3A3D46] hover:text-[#F59E0B]'
}

const handleOddsClick = (type) => {
  const odds = oddsValue(type)
  if (!odds || isOddsSelectionLocked(type)) return
  
  const marketKey = type === 'home' ? '1' : type === 'draw' ? 'X' : '2'
  const pick = type === 'home' ? '1' : type === 'draw' ? 'X' : '2'
  
  if (betStore.isSelected(props.game.id, marketKey)) {
    betStore.removeFromSlip(props.game.id, marketKey)
    return
  }
  
  const selection = {
    matchId: props.game.id,
    matchName: `${props.game.homeTeam} vs ${props.game.awayTeam}`,
    league: props.game.league,
    market: '1X2 | Full Time',
    marketKey: marketKey,
    market_key: '1X2',
    outcome_key: marketKey,
    pick: pick,
    odds,
    type: 'sports',
    time: props.game.time || '',
    date: props.game.date || ''
  }
  
  betStore.addToSlip(selection)
  betStore.isOpen = true
}
</script>

<style scoped>
/* Live time na magoli: rangi ya dhahabu (haigongwi na global amber->blue overrides) */
.live-highlight {
  color: #f59e0b;
}

.odds-btn {
  isolation: isolate;
  transition:
    transform 160ms ease,
    box-shadow 160ms ease,
    border-color 160ms ease,
    background-color 160ms ease;
}

.odds-btn::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: inherit;
  background: radial-gradient(circle at center, rgba(245, 158, 11, 0.16), transparent 75%);
  z-index: 1;
  opacity: 0;
  pointer-events: none;
  transition: opacity 160ms ease;
}

.odds-glow:hover {
  transform: translateY(-1px);
  box-shadow: 0 0 12px rgba(245, 158, 11, 0.18);
}
.odds-glow:hover::before,
.odds-btn.selected::before {
  opacity: 1;
}

.odds-btn.selected {
  box-shadow: 0 0 0 1px rgba(245, 158, 11, 0.35), 0 0 14px rgba(245, 158, 11, 0.2);
}

.odds-btn:active:not(:disabled) {
  transform: scale(0.97);
}

@media (prefers-reduced-motion: reduce) {
  .odds-btn {
    transition: none;
  }
}
</style>