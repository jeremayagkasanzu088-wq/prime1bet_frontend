<!-- SportsPage.vue -->
<template>
  <div class="live-page mx-auto bg-white pb-10">
    <!-- Loading State -->
    <SportsPageSkeleton v-if="isLoading" />
    
    <!-- Actual Content -->
    <template v-else>
      <!-- ══ SPORTS FILTER TABS ══ -->
      <div class="sticky top-0 z-20 live-tabs-bar border-b border-gray-200 shadow-sm">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex overflow-x-auto gap-1 py-2 scrollbar-hide">
            <button
              v-for="sport in sportsFilter"
              :key="sport.id"
              @click="selectedSport = sport.id"
              class="flex items-center gap-1.5 px-4 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap transition-all duration-200 flex-shrink-0"
              :class="selectedSport === sport.id
                ? 'live-tab-active text-white shadow-md'
                : 'text-gray-600 hover:bg-gray-100 hover:text-[#173247]'"
            >
              <span>{{ sport.icon }}</span>
              {{ sport.name }}
              <span class="text-[10px] opacity-60 ml-0.5">({{ sport.count }})</span>
            </button>
          </div>
        </div>
      </div>

      <!-- ══ SPORTS CONTENT ══ -->
      <div class="max-w-7xl mx-auto px-0">

        <MatchCard
          v-for="game in filteredGames"
          :key="game.id"
          :game="game"
          @click="navigateToMatch(game.id)"
        />

        <!-- No Live Matches -->
        <div v-if="filteredGames.length === 0" class="text-center py-12">
          <div class="text-5xl mb-3">🏟️</div>
          <p class="text-gray-600 text-sm">No live matches available for this sport right now</p>
          <p class="text-gray-500 text-xs mt-1">Check back soon when matches begin</p>
        </div>

      </div>
    </template>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'
import { storeToRefs } from 'pinia'
import MatchCard from '../../../components/betting/match Card/MatchCard.vue'
import SportsPageSkeleton from '../../../components/skeletons/sport/SportsPageSkeleton.vue'
import { useMatchStore } from '../../../stores/match/useMatchStore.js'

const router = useRouter()
const matchStore = useMatchStore()
const { liveMatches, loading } = storeToRefs(matchStore)

// ---- State ----
const isLoading = ref(liveMatches.value.length === 0)
const selectedSport = ref('all')
const allGames = ref([])

// ---- Navigation ----
const navigateToMatch = (matchId) => {
  router.push({
    name: 'sport-detail',
    params: { id: matchId }
  })
}

// ---- Sports Filter Tabs ----
const sportsFilter = ref([
  { id: 'all', name: 'All Sports', icon: '⚽', count: 0 },
  { id: 'football', name: 'Football', icon: '⚽', count: 0 },
  { id: 'basketball', name: 'Basketball', icon: '🏀', count: 0 },
  { id: 'tennis', name: 'Tennis', icon: '🎾', count: 0 },
  { id: 'cricket', name: 'Cricket', icon: '🏏', count: 0 },
  { id: 'rugby', name: 'Rugby', icon: '🏉', count: 0 }
])

// ---- Detect sport from league name ----
const detectSport = (league) => {
  const l = (league || '').toLowerCase()
  if (l.includes('basketball') || l.includes('nba')) return 'basketball'
  if (l.includes('tennis') || l.includes('wimbledon')) return 'tennis'
  if (l.includes('cricket') || l.includes('icc')) return 'cricket'
  if (l.includes('rugby')) return 'rugby'
  return 'football'
}

// ============================================
// 🔄 TRANSFORM MATCH LOGIC
// ============================================
const transformMatch = (dbMatch) => {
  const odds1X2 = dbMatch.odds?.['1X2'] || dbMatch.odds || {}

  return {
    id: dbMatch.id || dbMatch.match_id,
    league: dbMatch.league || 'Unknown League',
    time: dbMatch.time || dbMatch.match_time || '',
    date: dbMatch.date || dbMatch.match_date || '',
    source: dbMatch.source || null,
    elapsed_minute: dbMatch.live_minute ?? dbMatch.elapsed_minute ?? dbMatch.current_minute,
    live_minute: dbMatch.live_minute ?? null,
    live_status: dbMatch.live_status ?? null,
    status: dbMatch.status || 'LIVE',
    live: true,
    sport: detectSport(dbMatch.league),
    homeTeam: dbMatch.home_team || dbMatch.homeTeam || 'Unknown',
    awayTeam: dbMatch.away_team || dbMatch.awayTeam || 'Unknown',
    currentScore: dbMatch.current_score || dbMatch.score || { home: 0, away: 0 },
    predetermined_script: dbMatch.predetermined_script,
    markets: dbMatch.markets,
    odds: {
      home: parseFloat(odds1X2['1'] || odds1X2.home) || null,
      draw: parseFloat(odds1X2['X'] || odds1X2.draw) || null,
      away: parseFloat(odds1X2['2'] || odds1X2.away) || null
    },
    _raw: dbMatch
  }
}

// ---- Load Live Games Only ----
const loadGames = async () => {
  if (liveMatches.value.length > 0) {
    allGames.value = liveMatches.value.map(transformMatch)
    updateSportCounts()
    isLoading.value = false
  } else {
    isLoading.value = true
  }

  // Direct fetch - usisubiri upcoming; watcher ita-update UI mara live inapofika.
  matchStore.fetchAllMatches().catch((error) => {
    console.error('Error loading live sports games:', error)
    isLoading.value = false
  })
}

// Update sport counts dynamically
const updateSportCounts = () => {
  const counts = {}
  allGames.value.forEach(game => {
    counts[game.sport] = (counts[game.sport] || 0) + 1
  })
  sportsFilter.value.forEach(sport => {
    if (sport.id === 'all') {
      sport.count = allGames.value.length
    } else {
      sport.count = counts[sport.id] || 0
    }
  })
}

// ---- Computed Filtered Games ----
const filteredGames = computed(() => {
  return selectedSport.value === 'all' 
    ? allGames.value 
    : allGames.value.filter(g => g.sport === selectedSport.value)
})

// Watch liveMatches updates in real-time
watch(liveMatches, (newLiveMatches) => {
  allGames.value = newLiveMatches.map(transformMatch)
  updateSportCounts()
  isLoading.value = false
})

onMounted(() => {
  loadGames()
  matchStore.initMatchSocket()
})

onUnmounted(() => {
  matchStore.disconnectSocket()
})
</script>

<style scoped>
/* White live page (light theme) */
.live-page {
  background-color: #ffffff;
  min-height: 100vh;
}
.live-tabs-bar {
  background-color: #ffffff;
}
.live-tab-active {
  background-color: #168fc4;
  box-shadow: 0 4px 12px rgba(22, 143, 196, 0.3);
}

/* Hide scrollbar for filter tabs */
.scrollbar-hide::-webkit-scrollbar {
  display: none;
}
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
}

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 4px;
}
::-webkit-scrollbar-track {
  background: #f1f5f9;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 10px;
}
::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

/* Animations */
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

/* Sticky header offset */
.sticky {
  position: sticky;
}
</style>