<template>
  <div class="prime-bet-detail p-0 bg-white">
    <div class="max-w-2xl mx-auto px-2 py-3">
      
      <!-- Bet ID Header -->
      <div class="px-1 py-2 bg-white flex items-center justify-between border-b border-gray-200 mb-3">
        <div class="flex items-center gap-3">
          <button 
            class="flex items-center gap-2 text-[#173247] hover:text-[#168FC4] transition-colors group"
            @click="goBack"
            aria-label="Go back to bets"
          >
            <svg class="w-6 h-6 group-hover:-translate-x-0.5 transition-transform" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <polyline points="15 18 9 12 15 6"/>
            </svg>
          </button>
          
          <span class="text-[#173247] font-mono font-bold text-sm tracking-wider">
            Bet ID:#{{ bet?.ticket_code || route.params.ticket_code }}
          </span>
        </div>
      </div>

      <!-- Loading -->
      <div v-if="isLoading" class="bg-white border border-gray-200 rounded-xl p-8">
        <div class="flex items-center justify-center gap-3">
          <div class="w-5 h-5 border-2 border-[#168FC4] border-t-transparent rounded-full animate-spin"></div>
          <span class="text-gray-600">Loading bet details...</span>
        </div>
      </div>

      <!-- Bet Details -->
      <div v-else-if="bet" class="space-y-0">
        
        <!-- Status Banner -->
        <div 
          class="prime-bet-status p-4 rounded-t-xl flex items-center justify-between gap-3"
          :class="bannerTheme.panel"
        >
          <div class="flex items-center gap-3">
            <span class="text-4xl">{{ isWon ? '🏆' : isLost ? '😔' : isCashedOut ? '💰' : '⏳' }}</span>
            <div>
              <p class="font-bold text-base" :class="bannerTheme.title">
                {{ isWon ? 'Bet Won!' : isLost ? 'Bet Lost' : isCashedOut ? 'Bet Cashed Out!' : 'Bet in Progress' }}
              </p>
              <p class="text-sm font-semibold mt-1" :class="bannerTheme.sub">
                {{ isWon ? 'Congratulations on your win!' : isLost ? '💪 Better luck next time!' : isCashedOut ? '🎯 You locked in your payout early' : '⏳ Waiting for results...' }}
              </p>
            </div>
          </div>
          <span 
            class="px-4 py-2 text-xs font-bold rounded-full shrink-0"
            :class="bannerTheme.badge"
          >
            {{ isWon ? 'WON' : isLost ? 'LOST' : isCashedOut ? 'CASHED OUT' : 'OPEN' }}
          </span>
        </div>

        <!-- Main Card -->
        <div class="bg-white border border-t-0 border-gray-200 rounded-b-xl overflow-hidden shadow-sm">
          
          <!-- Stats -->
          <div class="px-4 py-3 space-y-2.5">
            <!-- Total Odds -->
            <div class="flex items-center justify-between">
              <p class="text-xs uppercase tracking-wider text-[#4B5563] font-semibold">Total Odds</p>
              <p class="text-[#173247] font-bold text-sm tabular-nums">{{ totalOdds.toFixed(2) }}</p>
            </div>
            
            <!-- Stake -->
            <div class="flex items-center justify-between">
              <p class="text-xs uppercase tracking-wider text-[#4B5563] font-semibold">Stake</p>
              <p class="text-[#173247] font-bold text-sm tabular-nums">TZS {{ formatNumber(stakeAmount) }}</p>
            </div>
            
            <!-- Potential Win -->
            <div class="flex items-center justify-between">
              <p class="text-xs uppercase tracking-wider text-[#4B5563] font-semibold">Potential Win</p>
              <p class="text-[#173247] font-bold text-sm tabular-nums">TZS {{ formatNumber(potentialWin) }}</p>
            </div>
            
            <!-- Tax -->
            <div class="flex items-center justify-between">
              <p class="text-xs uppercase tracking-wider text-[#4B5563] font-semibold">Tax (12%)</p>
              <p class="text-[#4B5563] font-semibold text-sm tabular-nums">- TZS {{ formatNumber(tax) }}</p>
            </div>
          </div>

          <!-- Net Payout -->
          <div class="px-4 py-3.5 bg-[#F7FBFD] border-t border-gray-200">
            <div class="flex items-center justify-between">
              <p class="text-sm text-[#173247] font-bold">Payout</p>
              <div class="text-right">
                <p class="text-[#0878B5] font-bold text-base tabular-nums">
                  TZS {{ formatNumber(payout) }}
                </p>
                <span v-if="resultLabel" class="text-xs font-bold" :class="resultTextClass">
                  {{ resultLabel }}
                </span>
              </div>
            </div>
          </div>
        </div>

        <!-- Cash Out Panel (below payout) -->
        <div v-if="cashoutValue > 0" class="mt-3">
        
            <button
              class="w-full py-3 cursor-pointer rounded-xl bg-[#168FC4] text-white font-bold text-sm hover:bg-[#0878B5] transition-colors shadow-sm"
              @click="showCashOutModal = true"
            >
              Request Cash Out
            </button>
          <!-- </div> -->
        </div>

        <!-- Share Your Win -->
        <div v-if="!isOpen" class="mt-4">
         

            <!-- Share Result (opens WhatsApp) -->
            <button
              class="w-full py-3 rounded-xl bg-[#168FC4] text-white font-bold text-sm flex items-center justify-center gap-2 hover:bg-[#0878B5] transition-colors shadow-sm"
              title="Share this result via WhatsApp"
              @click="shareWin('whatsapp')"
            >
              <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <circle cx="18" cy="5" r="3"/>
                <circle cx="6" cy="12" r="3"/>
                <circle cx="18" cy="19" r="3"/>
                <line x1="8.59" y1="13.51" x2="15.42" y2="17.49"/>
                <line x1="15.41" y1="6.51" x2="8.59" y2="10.49"/>
              </svg>
              SHARE YOUR WIN
            </button>
     
        </div>

        <!-- Selections - Using bookingCode selections -->
        <div v-if="selections.length > 0" class="mt-2">
          <div class="bg-white rounded-xl border border-gray-200 shadow-sm overflow-hidden">

            <!-- Header -->
            <div class="flex items-center justify-between px-4 py-3 bg-[#F7FBFD] border-b border-gray-200">
              <div class="flex items-center gap-2.5">
                <span class="w-7 h-7 rounded-lg bg-[#EAF6FB] ring-1 ring-[#B9E0F2] flex items-center justify-center shrink-0">
                  <svg class="w-4 h-4 text-[#0878B5]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2"/>
                    <rect x="9" y="3" width="6" height="4" rx="2"/>
                  </svg>
                </span>
                <div class="leading-tight">
                  <h3 class="text-sm font-bold text-[#173247] tracking-tight">Selections</h3>
                  <p class="text-xs font-semibold text-[#0878B5]">{{ selections.length }} {{ selections.length === 1 ? 'pick' : 'picks' }}</p>
                </div>
              </div>
              <span
                class="text-xs font-bold uppercase tracking-wide rounded-full px-2.5 py-1 border"
                :class="selectionsSummary === 'Open'
                  ? 'text-[#0878B5] bg-[#EAF6FB] border-[#B9E0F2]'
                  : 'text-white bg-[#168FC4] border-[#168FC4]'"
              >
                {{ selectionsSummary }}
              </span>
            </div>

            <!-- Items -->
            <div>
              <div
                v-for="(selection, index) in selections"
                :key="index"
                class="relative px-4 py-3 border-b border-slate-100 last:border-b-0 hover:bg-slate-50/60 transition-colors"
              >
                <!-- Result accent bar -->
                <span
                  class="absolute left-0 top-3 bottom-3 w-[3px] rounded-r-full"
                  :class="getAccentClass(selection.result)"
                ></span>

                <!-- Time / Live + Odds -->
                <div class="flex items-center justify-between gap-3">
                  <div class="flex items-center gap-1.5 min-w-0 text-[11px] font-medium text-[#4B5563]">
                    <svg class="w-3 h-3 font-bold text-[#4B5563] shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <circle cx="12" cy="12" r="9"/>
                      <polyline points="12 7 12 12 15 14"/>
                    </svg>
                    <span v-if="isMatchHalfTime(selection)" class="inline-flex items-center gap-1.5 text-[#0878B5] font-bold uppercase tracking-wide">
                      HT
                    </span>
                    <span v-else-if="isMatchPlaying(selection)" class="inline-flex items-center gap-1.5 live-highlight font-bold uppercase tracking-wide">
                      <span class="live-dot w-1.5 h-1.5 rounded-full animate-pulse"></span>
                      {{ getLiveMinute(selection) || 'Live' }}
                    </span>
                    <span v-else-if="selection.time || selection.date" class="font-semibold text-[#4B5563] truncate">{{ formatUpcomingTime(selection.date, selection.time) }}</span>
                  </div>

                  <span class="shrink-0 text-sm font-bold text-[#173247] tabular-nums">
                    {{ parseFloat(selection.odds).toFixed(2) }}
                  </span>
                </div>

                <!-- Match name -->
                <p class="mt-1.5 text-sm font-bold text-[#173247] leading-snug truncate">
                  {{ selection.matchName || 'Match' }}
                </p>

                <!-- League + Score -->
                <div class="mt-1 flex items-center justify-between gap-2">
                  <span class="text-xs font-medium text-[#4B5563] truncate">{{ selection.league || '' }}</span>
                  <span
                    v-if="isMatchStarted(selection)"
                    class="shrink-0 text-xs font-bold tabular-nums"
                    :class="isMatchPlaying(selection) ? 'live-highlight' : 'text-[#173247]'"
                  >
                    {{ selection.score ? `${selection.score.home} - ${selection.score.away}` : '0 - 0' }}
                  </span>
                </div>

                <!-- Market / Pick + Result -->
                <div class="mt-2 flex items-end justify-between gap-2">
                  <div class="min-w-0 flex gap-3 items-center justify-center">
                    <p class="text-[11px] font-bold text-[#4B5563] truncate">{{ getMarketDisplay(selection.marketType) }}</p>
                    <p class="text-xs font-bold text-[#173247] truncate">{{ getSelectionDisplay(selection) }}</p>
                  </div>
                  <span
                    v-if="isMatchFinished(selection)"
                    class="shrink-0 text-xs font-bold uppercase tracking-wide"
                    :class="getResultClass(selection.result)"
                  >
                    {{ selection.result || 'PENDING' }}
                  </span>
                  <span
                    v-else-if="isMatchHalfTime(selection)"
                    class="shrink-0 text-[11px] font-bold uppercase tracking-wide text-[#0878B5]"
                  >
                    HT
                  </span>
                  <span
                    v-else-if="isMatchPlaying(selection)"
                    class="shrink-0 text-[11px] font-bold uppercase tracking-wide live-highlight"
                  >
                    Live
                  </span>
                  <span
                    v-else
                    class="shrink-0 text-[11px] font-bold uppercase tracking-wide text-[#0878B5]"
                  >
                    Open
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- No Selections -->
        <div v-else class="mt-4 p-4 bg-white border border-gray-200 rounded-xl text-center">
          <p class="text-gray-500 text-sm">No selections found for this bet.</p>
        </div>

        <!-- Timestamps & Actions -->
        <div class="mt-4 bg-white border border-gray-200 rounded-xl p-4">
          <div class="flex flex-col items-center justify-center gap-3">
            <div class="flex flex-wrap items-center gap-2 justify-center">
              <p class="text-xs tracking-wider text-[#4B5563] font-semibold uppercase">Bet Placed on</p>
              <p class="text-[#173247] text-xs font-medium">{{ formatDate(bet.created_at) }}</p>
            </div>
            <div class="flex flex-row items-center gap-4 justify-center flex-wrap">
              <div class="flex flex-row gap-1.5 items-center justify-center">
                <div class="w-0 h-0 border-l-[7px] border-r-[7px] border-b-[8px] border-l-transparent border-r-transparent border-b-slate-400"></div>
                <span class="text-[#4B5563] text-xs font-semibold">Pending</span>
              </div>
              <div class="flex flex-row gap-1.5 items-center justify-center">
                <div class="w-0 h-0 border-l-[7px] border-r-[7px] border-b-[8px] border-l-transparent border-r-transparent border-b-[#16A34A]"></div>
                <span class="text-[#4B5563] text-xs font-semibold">Won</span>
              </div>
              <div class="flex flex-row gap-1.5 items-center justify-center">
                <div class="w-0 h-0 border-l-[7px] border-r-[7px] border-b-[8px] border-l-transparent border-r-transparent border-b-[#DC2626]"></div>
                <span class="text-[#4B5563] text-xs font-semibold">Lost</span>
              </div>
              <div class="flex flex-row gap-1.5 items-center justify-center">
                <div class="w-0 h-0 border-l-[7px] border-r-[7px] border-b-[8px] border-l-transparent border-r-transparent border-b-slate-500"></div>
                <span class="text-[#4B5563] text-xs font-semibold">Void</span>
              </div>
            </div>
          </div>
        </div>
        
        <div class="flex flex-col items-center justify-center text-center py-3 px-2">
          <p class="text-[#4B5563] text-xs font-medium leading-relaxed">
            All Bets are accepted and settled in accordance with our
            <span class="underline font-semibold">Terms and Conditions</span> and
            <span class="underline font-semibold">Rules</span>
          </p>
        </div>

        <!-- Cashout Modal -->
        <CashOutModal
          v-if="showCashOutModal"
          :bet-id="bet.id"
          :cashout-value="cashoutValue"
          :stake="stakeAmount"
          :potential-win="potentialWin"
          @close="showCashOutModal = false"
          @cashed-out="onCashedOut"
        />
      </div>

      <!-- Not Found -->
      <div v-else class="text-center py-12">
        <div class="w-16 h-16 mx-auto mb-4 rounded-full bg-white flex items-center justify-center">
          <svg class="w-8 h-8 text-[#333]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
            <path d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2"/>
            <rect x="9" y="3" width="6" height="4" rx="2"/>
          </svg>
        </div>
        <p class="text-gray-600 font-medium">Bet not found</p>
        <button 
          class="mt-4 text-[#0878B5] hover:text-[#168FC4] font-semibold transition-colors"
          @click="goBack"
        >
          Go back to bets
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { useBetStore } from '../../stores/bet/betStore.js'
import CashOutModal from '../../components/bet/CashOutModal.vue'
import * as shareUtil from '../../utils/share.js'

const router = useRouter()
const route = useRoute()
const betStore = useBetStore()

const bet = ref(null)
const selections = ref([])
const isLoading = ref(false)
const showCashOutModal = ref(false)
let betRefreshInterval = null
let isRefreshingBet = false

// ---- Market Display ----
const marketMap = {
  '1X2': '1X2 | Full Time',
  'Double Chance': 'Double Chance | Full Time',
  'Double_Chance': 'Double Chance | Full Time',
  'BTTS': 'Both Teams To Score | Full Time',
  'Over/Under': 'Over/Under | Full Time',
  'Over_Under': 'Over/Under | Full Time',
  'Correct Score': 'Correct Score | Full Time',
  'Correct_Score': 'Correct Score | Full Time',
  'CS_FH': 'Correct Score | First Half',
  'CS_SH': 'Correct Score | Second Half',
  'Handicap': 'Handicap | Full Time',
  'HT_FT': 'Half Time/Full Time',
  'BTTS_Win': 'BTTS & Match Result',
  'Odd_Even': 'Total Goals (Odd/Even)',
  'Total_Goals': 'Exact Total Goals',
  'Both_Halves': 'Goals In Both Halves',
  'First_Last_Goal': 'First/Last Goal',
  'Highest_Scoring_Half': 'Highest Scoring Half',
  'Clean_Sheet': 'Clean Sheet'
}

const getMarketDisplay = (marketKey) => {
  const clean = typeof marketKey === 'string' ? marketKey.split('|')[0].trim() : ''
  return marketMap[clean] || marketMap[marketKey] || marketKey || '1X2 | Full Time'
}

const titleCaseWord = (w) => {
  if (w === undefined || w === null || w === '') return ''
  return String(w).charAt(0).toUpperCase() + String(w).slice(1).toLowerCase()
}

const formatOutcomeLabel = (outcomeKey) => {
  if (outcomeKey === undefined || outcomeKey === null) return ''
  const o = String(outcomeKey)

  if (o === '1') return '1'
  if (o === 'X') return 'Draw'
  if (o === '2') return '2'

  if (/^OVER\b/i.test(o)) return 'Over ' + o.replace(/^OVER[_ ]*/i, '').trim()
  if (/^UNDER\b/i.test(o)) return 'Under ' + o.replace(/^UNDER[_ ]*/i, '').trim()

  const parts = o.split('_')
  const joined = parts.map((p) => {
    if (/^[+\-]?\d+(\.\d+)?$/.test(p) || /^[0-9.]+[+]?$/.test(p)) return p
    return titleCaseWord(p)
  }).join(' ')

  return joined.trim()
}

// ---- Result Class ----
const getResultClass = (result) => {
  const r = String(result || '').toUpperCase()
  if (r === 'WON') return 'text-[#16A34A]'
  if (r === 'LOST') return 'text-[#DC2626]'
  if (r === 'VOID' || r === 'CANCELLED' || r === 'REFUNDED') return 'text-slate-500'
  return 'text-[#0878B5]'
}

const getAccentClass = (result) => {
  const r = String(result || '').toUpperCase()
  if (r === 'WON') return 'bg-[#16A34A]'
  if (r === 'LOST') return 'bg-[#DC2626]'
  if (r === 'VOID' || r === 'CANCELLED' || r === 'REFUNDED') return 'bg-slate-300'
  return 'bg-[#168FC4]'
}

const isMatchStarted = (selection) => {
  if (!selection) return false
  const status = String(selection.matchStatus || '').toUpperCase()
  return status !== 'UPCOMING' && status !== ''
}

const isMatchFinished = (selection) => {
  if (!selection) return false
  return String(selection.matchStatus || '').toUpperCase() === 'FINISHED'
}

const isMatchPlaying = (selection) => {
  return isMatchStarted(selection) && !isMatchFinished(selection)
}

const wonSelectionsCount = computed(() =>
  selections.value.filter((s) => String(s?.result || '').toUpperCase() === 'WON').length
)
const settledSelectionsCount = computed(() =>
  selections.value.filter((s) => ['WON', 'LOST', 'VOID', 'CANCELLED', 'REFUNDED'].includes(String(s?.result || '').toUpperCase())).length
)
const selectionsSummary = computed(() => {
  if (selections.value.length === 0) return ''
  if (settledSelectionsCount.value > 0) return `${wonSelectionsCount.value}/${selections.value.length} won`
  if (selections.value.some((s) => isMatchPlaying(s))) return 'Live'
  return 'Open'
})

const isMatchHalfTime = (selection) => {
  if (!selection) return false
  const liveStatus = String(selection.live_status || '').toUpperCase()
  const status = String(selection.matchStatus || '').toUpperCase()
  return liveStatus === 'HT' || status === 'HALF_TIME'
}

const formatLivePeriod = (minute) => {
  if (!Number.isFinite(minute)) return ''
  if (minute >= 90) return "2H | 90+'"
  const period = minute <= 45 ? '1H' : '2H'
  return `${period} | ${minute}'`
}

const getLiveMinute = (selection) => {
  if (!selection) return ''

  // 1. Dakika halisi ya provider (live_minute) — hii ndiyo Home/Sport/Live zinatumia
  const providerMinute = parseInt(selection.live_minute ?? '', 10)
  if (!isNaN(providerMinute)) {
    return formatLivePeriod(providerMinute)
  }

  // 2. FOOTBALL_API bila dakika: onyesha LIVE tu (kama MatchCard) ili kusiwe na tofauti
  if (selection.source === 'FOOTBALL_API') return ''

  // 3. Mechi za script: hesabu kwa saa lakini toa mapumziko (halftime break)
  //    ili dakika isipite 45 wakati mechi iko mapumziko.
  const timeParts = String(selection.time || '').trim().toLowerCase().match(/^(\d{1,2}):(\d{2})\s*(am|pm)?$/)
  if (selection.date && timeParts) {
    let hours = parseInt(timeParts[1], 10)
    const minutes = parseInt(timeParts[2], 10)
    if (timeParts[3] === 'pm' && hours < 12) hours += 12
    if (timeParts[3] === 'am' && hours === 12) hours = 0
    const start = new Date(`${selection.date} ${String(hours).padStart(2, '0')}:${String(minutes).padStart(2, '0')}`)
    if (!isNaN(start.getTime())) {
      const wallMinutes = Math.floor((Date.now() - start.getTime()) / 60000)
      if (wallMinutes >= 0) {
        const script = selection.predetermined_script || {}
        const firstHalfEnd = 45 + (Number(script.extra_time_mins?.ht) || 1)
        const halftimeBreak = Number(script.halftime_break_mins) || 15
        let minute = wallMinutes
        if (minute > firstHalfEnd + halftimeBreak) {
          minute -= halftimeBreak
        } else if (minute > firstHalfEnd) {
          minute = firstHalfEnd
        }
        return formatLivePeriod(minute)
      }
    }
  }

  // 4. Fallback
  const em = parseInt(selection.elapsed_minute ?? '', 10)
  if (!isNaN(em)) return formatLivePeriod(em)
  return ''
}

// ---- Selection Display ----
const getSelectionDisplay = (selection) => {
  if (!selection) return 'N/A'
  const type = selection.selectionType || selection.pick || ''
  if (!type) return 'N/A'
  return formatOutcomeLabel(type)
}

// ---- Computed ----
const betStatus = computed(() => {
  if (!bet.value) return 'unknown'
  
  const status = (bet.value.status || '').toUpperCase()
  const result = (bet.value.result || '').toUpperCase()
  
  if (status === 'SETTLED') {
    if (result === 'WON') return 'won'
    if (result === 'LOST') return 'lost'
    if (result === 'CASHED_OUT') return 'cashed-out'
    return 'settled'
  }
  
  if (status === 'OPEN' || status === 'PENDING') {
    return 'open'
  }
  
  if (result === 'WON') return 'won'
  if (result === 'LOST') return 'lost'
  
  return 'unknown'
})

const isWon = computed(() => betStatus.value === 'won')
const isLost = computed(() => betStatus.value === 'lost')
const isOpen = computed(() => betStatus.value === 'open')
const isCashedOut = computed(() => betStatus.value === 'cashed-out')

const resultLabel = computed(() => {
  if (isWon.value) return 'WON'
  if (isLost.value) return 'LOST'
  if (isCashedOut.value) return 'CASHED OUT'
  return ''
})

const resultTextClass = computed(() => {
  if (isWon.value) return 'text-[#16A34A]'
  if (isLost.value) return 'text-[#DC2626]'
  if (isCashedOut.value) return 'text-[#0878B5]'
  return 'text-[#0878B5]'
})

const bannerTheme = computed(() => {
  if (isLost.value) {
    return {
      panel: 'bg-[#FEF2F2] border border-[#FECACA]',
      title: 'text-[#991B1B]',
      sub: 'text-[#B91C1C]',
      badge: 'bg-[#DC2626] text-white'
    }
  }
  if (isWon.value) {
    return {
      panel: 'bg-[#ECFDF5] border border-[#A7F3D0]',
      title: 'text-[#065F46]',
      sub: 'text-[#047857]',
      badge: 'bg-[#16A34A] text-white'
    }
  }
  if (isCashedOut.value) {
    return {
      panel: 'bg-[#EAF6FB] border border-[#B9E0F2]',
      title: 'text-[#173247]',
      sub: 'text-[#4B5563]',
      badge: 'bg-[#0878B5] text-white'
    }
  }
  return {
    panel: 'bg-[#EAF6FB] border border-[#B9E0F2]',
    title: 'text-[#173247]',
    sub: 'text-[#4B5563]',
    badge: 'bg-[#168FC4] text-white'
  }
})

// ---- Cashout ----
const cashoutValue = computed(() => {
  if (!bet.value) return 0
  const value = parseFloat(bet.value.cashout_value)
  return isNaN(value) ? 0 : value
})

// ---- Bet Calculations ----
const stakeAmount = computed(() => {
  if (!bet.value) return 0
  return parseFloat(bet.value.stake) || 0
})

const totalOdds = computed(() => {
  if (!bet.value) return 0
  const odds = parseFloat(bet.value.total_odds) || parseFloat(bet.value.totalOdds) || parseFloat(bet.value.odds) || 1.00
  return odds
})

const potentialWin = computed(() => {
  const dbValue = parseFloat(bet.value?.possible_win)
  if (!isNaN(dbValue) && dbValue > 0) return dbValue
  if (!stakeAmount.value || !totalOdds.value) return 0
  return Math.round(stakeAmount.value * (totalOdds.value - 1))
})

const tax = computed(() => {
  const dbValue = parseFloat(bet.value?.tax)
  if (!isNaN(dbValue) && dbValue > 0) return dbValue
  if (!potentialWin.value) return 0
  return Math.round(potentialWin.value * 0.12)
})

const payout = computed(() => {
  if (!bet.value) return 0
  if (isLost.value) return 0
  if (!isOpen.value) {
    const actual = parseFloat(bet.value.cashout_amount) || parseFloat(bet.value.payout)
    return isNaN(actual) ? 0 : actual
  }
  const dbValue = parseFloat(bet.value.payout)
  if (!isNaN(dbValue) && dbValue > 0) return dbValue
  if (!potentialWin.value) return 0
  return Math.round((potentialWin.value - tax.value) + stakeAmount.value)
})

// ---- Helpers ----
const formatNumber = (value) => {
  if (value === undefined || value === null) return '0.00'
  const num = parseFloat(value)
  if (isNaN(num)) return '0.00'
  return num.toLocaleString('en-US', {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
  })
}

// ---- Upcoming Match Time Formatting (same as MatchCard.vue) ----
const formatUpcomingTime = (dateStr, timeStr) => {
  if (!dateStr && !timeStr) return timeStr || ''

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

    const today = new Date()
    const isToday =
      matchDateObj.getDate() === today.getDate() &&
      matchDateObj.getMonth() === today.getMonth() &&
      matchDateObj.getFullYear() === today.getFullYear()

    const timeFormatted = matchDateObj.toLocaleTimeString('en-US', {
      hour: 'numeric',
      minute: '2-digit',
      hour12: true
    })

    if (isToday) {
      return `${timeFormatted} Today`
    } else {
      const dayName = matchDateObj.toLocaleDateString('en-US', { weekday: 'short' })
      const dayNum = String(matchDateObj.getDate()).padStart(2, '0')
      const monthNum = String(matchDateObj.getMonth() + 1).padStart(2, '0')
      return `${timeFormatted} ${dayName} ${dayNum}/${monthNum}`
    }
  } catch (err) {
    return timeStr || dateStr || ''
  }
}

const formatDate = (dateString) => {
  if (!dateString) return 'N/A'
  try {
    const date = new Date(dateString)
    if (isNaN(date.getTime())) return 'N/A'
    const dayName = date.toLocaleDateString('en-US', { weekday: 'short' })
    const dayNum = String(date.getDate()).padStart(2, '0')
    const monthNum = String(date.getMonth() + 1).padStart(2, '0')
    const year = date.getFullYear()
    const timeFormatted = date.toLocaleTimeString('en-US', {
      hour: 'numeric',
      minute: '2-digit',
      hour12: true
    }).toLowerCase()
    return `${dayName} ${dayNum}/${monthNum}/${year} at ${timeFormatted}`
  } catch {
    return 'N/A'
  }
}

// ---- Cashout success handler ----
// Keep the wizard open so the user sees the success step. Refresh the bet in
// place (without the page loading state) and let the modal close on "Done".
const onCashedOut = (data) => {
  const id = route.params.id
  const updatedBet = betStore.userBets?.find(b => String(b.id) === String(id))

  if (updatedBet) {
    bet.value = { ...updatedBet }
    mapSelections(updatedBet.selections || [])
    return
  }

  if (data && bet.value) {
    bet.value = {
      ...bet.value,
      ...data,
      status: data.status || 'SETTLED',
      result: data.result || 'CASHED_OUT',
      payout: data.payout ?? data.cashout_amount ?? bet.value.payout,
      cashout_amount: data.cashout_amount ?? data.payout ?? bet.value.cashout_amount,
      cashout_value: null
    }
    mapSelections(data.selections || bet.value.selections || [])
  }
}

// ---- Load Bet ----
const loadBet = async () => {
  const id = route.params.id
  if (!id) {
    router.push('/bets')
    return
  }

  isLoading.value = true
  try {
    // Find bet in store (has embedded selections)
    const existingBet = betStore.userBets?.find(b => String(b.id) === String(id))
    if (existingBet) {
      bet.value = existingBet
      mapSelections(existingBet.selections)
      refreshOpenBet()
      return
    }

    // If not found and we have a ticket code, try public ticket API
    const response = await betStore.fetchBetByTicket(id)
    if (response && response.data) {
      bet.value = response.data
      mapSelections(response.data.selections)
    } else {
      bet.value = null
    }
  } catch (error) {
    console.error('Error loading bet:', error)
    bet.value = null
  } finally {
    isLoading.value = false
  }
}

const refreshOpenBet = async () => {
  if (!isOpen.value || !bet.value || isRefreshingBet) return

  const ticketCode = bet.value.ticket_code || route.params.id
  isRefreshingBet = true
  try {
    const response = await betStore.fetchBetByTicket(ticketCode)
    if (!response?.success || !response.data) {
      console.error('Error refreshing bet details:', response?.error || 'Invalid bet response')
      return
    }

    bet.value = response.data
    mapSelections(response.data.selections)
  } finally {
    isRefreshingBet = false
  }
}

// ---- Map backend embedded selections to display format ----
const mapSelections = (rawSelections) => {
  const raw = rawSelections || []
  selections.value = raw.map((sel) => {
    const m = sel.match || {}
    return {
      time: m.time || '',
      date: m.date || '',
      matchName: `${m.home_team || ''} vs ${m.away_team || ''}`,
      odds: sel.odds_at_placement || sel.odds || 1,
      league: m.league || '',
      score: m.current_score || null,
      matchStatus: m.status || '',
      source: m.source || null,
      live_minute: m.live_minute ?? null,
      live_status: m.live_status ?? null,
      predetermined_script: m.predetermined_script || null,
      elapsed_minute: m.live_minute ?? m.elapsed_minute ?? m.current_minute ?? null,
      marketType: sel.market_key || sel.market || '1X2',
      result: sel.status || 'PENDING',
      selectionType: sel.outcome_key || sel.pick || ''
    }
  })
}

// ---- Share Win ----
const ticketCode = computed(() => bet.value?.ticket_code || bet.value?.ticketCode || '')

const publicShareUrl = computed(() => {
  if (!ticketCode.value) return ''
  return `${shareUtil.getShareOrigin()}/share/bet/${ticketCode.value}`
})

const buildShareText = () => {
  const statusWord = isWon.value ? '🏆 I just WON' : isLost.value ? '😔 Bet lost' : '⏳ Check out my bet'
  return `${statusWord} on Prime1Bet! Bet ID: #${bet.value?.id} Payout: ${formatNumber(payout.value)} TZS`
}

const shareWin = async (platform) => {
  const url = publicShareUrl.value
  if (!url) return

  if (platform === 'whatsapp') {
    shareUtil.shareWhatsApp(`${buildShareText()}\n\n${url}`)
  } else if (platform === 'facebook') {
    shareUtil.shareFacebook(url)
  } else if (platform === 'instagram') {
    // Instagram haina web share-intent; nakili link
    await copyToClipboard(`Join me on Prime1Bet & see my result: ${url}`)
  } else if (platform === 'copy') {
    await copyToClipboard(`I just shared a bet on Prime1Bet. View it here: ${url}`)
  } else {
    // Native share (default)
    if (navigator.share) {
      try {
        await navigator.share({ title: 'Prime1Bet', text: buildShareText(), url })
      } catch (err) {
        if (err.name !== 'AbortError') {
          await copyToClipboard(`${buildShareText()}\n${url}`)
        }
      }
    } else {
      await copyToClipboard(`${buildShareText()}\n${url}`)
    }
  }
}

const copyToClipboard = async (text) => {
  await shareUtil.copyToClipboard(text)
  alert('✅ Copied to clipboard!')
}

// ---- Go Back ----
const goBack = () => {
  router.push('/bets')
}

// ---- Mounted ----
onMounted(() => {
  loadBet()
  betRefreshInterval = setInterval(refreshOpenBet, 60_000)
})

onUnmounted(() => {
  if (betRefreshInterval) clearInterval(betRefreshInterval)
})
</script>

<style scoped>
/* Live time na magoli: rangi ya dhahabu kama MatchCard */
.live-highlight {
  color: #f59e0b;
}
.live-dot {
  background-color: #f59e0b;
}

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 4px;
}
::-webkit-scrollbar-track {
  background: transparent;
}
::-webkit-scrollbar-thumb {
  background: #2A2A2A;
  border-radius: 10px;
}
::-webkit-scrollbar-thumb:hover {
  background: #F59E0B;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
.animate-spin {
  animation: spin 1s linear infinite;
}

@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
}
.animate-pulse {
  animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}

.bg-\[\#2A2A2A\]\/20 {
  background-color: rgba(42, 42, 42, 0.2);
}
</style>