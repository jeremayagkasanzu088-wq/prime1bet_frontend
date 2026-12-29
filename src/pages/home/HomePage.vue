<template>
  <div class="mx-auto">
    <!-- Loading State -->
    <HomePageSkeleton v-if="isLoading" />
    
    <!-- Actual Content -->
    <template v-else>
      <div class="bg-[#1A1A1A]">
        <HeroSection />
        <GamesTabs :games="displayGames" />

        <!-- No Matches Found -->
        <div v-if="upcomingLoaded && displayGames.length === 0" class="py-12 text-center bg-[#1A1A1A]">
          <div class="flex flex-col items-center justify-center gap-4">
            <svg class="w-20 h-20 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9.172 16.172a4 4 0 015.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
            </svg>

            <h3 class="text-xl font-bold text-gray-200">No Matches Found</h3>
            <p class="text-sm text-gray-400 max-w-sm">
              There are currently no upcoming matches available. Please check back later.
            </p>
            <button 
              @click="refreshMatches" 
              class="px-6 py-2 mt-2 text-sm font-semibold text-white transition-colors bg-amber-600 rounded-lg hover:bg-amber-700"
            >
              Refresh
            </button>
          </div>
        </div>


        <!-- LIVE MATCHES -->
        <div v-if="effectiveLiveGames.length > 0" class="mt-3">
          <MatchCard
            v-for="game in effectiveLiveGames"
            :key="'live-' + game.id"
            :game="game"
            @click="navigateToMatch(game.id)"
          />

          <div v-if="showViewAllLive" class="text-center bg-[#222222] border-y border-[#2A2A2A]">
            <button 
              @click="navigateToLive" 
              class="text-gray-200 hover:text-white py-2 cursor-pointer w-full font-semibold text-sm transition-colors"
            >
              View All Live ({{ liveDisplayGames.length }})
            </button>
          </div>
        </div>



        <!-- UPCOMING MATCHES -->
        <MatchCard
          v-for="game in displayGames"
          :key="game.id"
          :game="game"
          @click="navigateToMatch(game.id)"
        />

        <!-- View All Football -->
        <div v-if="displayGames.length > 0" class="text-center py-1.5 bg-gradient-to-b from-amber-600 via-amber-400 to-amber-600 backdrop-blur-sm">
          <button 
            @click="navigateToSports" 
            class="text-white hover:text-white/80 font-semibold text-sm transition-colors"
          >
            View All Football ({{ totalFootballGamesCount }})
          </button>
        </div>

        
        
        <RecentWinners :winners="recentWinners" :scroll-speed="1.5" />
      </div>
    </template>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch, onUnmounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { storeToRefs } from 'pinia'
import { useToast } from 'vue-toastification'
import MatchCard from '../../components/betting/match Card/MatchCard.vue'
import HeroSection from '../../components/ui/HeroSection/HeroCarousel.vue'
import RecentWinners from '../../components/main components/RecentWinners/RecentWinners.vue'
import GamesTabs from '../../components/ui/games/GamesTabs.vue'
import { useMatchStore } from '../../stores/match/useMatchStore.js'
import { useBookingCodeStore } from '../../stores/bookingCode/useBookingCodeStore.js'
import { useBetStore } from '../../stores/bet/betStore.js'
import HomePageSkeleton from '../../components/skeletons/home/HomePageSkeleton.vue'

const router = useRouter()
const route = useRoute()
const toast = useToast()
const bookingCodeStore = useBookingCodeStore()
const betStore = useBetStore()
const matchStore = useMatchStore()
const { upcomingMatches, liveMatches, loading } = storeToRefs(matchStore)

const isLoading = ref(upcomingMatches.value.length === 0 && liveMatches.value.length === 0)
const upcomingLoaded = ref(upcomingMatches.value.length > 0)
const allGames = ref([])
const displayGames = ref([])
const allLiveGames = ref([])
const liveDisplayGames = ref([])
// Timer ya auto-refresh (30s)
let autoRefreshTimer = null

const navigateToSports = () => router.push({ name: 'sports' })
const navigateToLive = () => router.push({ name: 'live' })
const navigateToMatch = (matchId) => router.push({ name: 'sport-detail', params: { id: matchId } })
const refreshMatches = async () => await loadGames(true)

// ============================================
// 🔄 TRANSFORM MATCH (UPCOMING ONLY)
// ============================================
const transformMatch = (dbMatch) => {
  const odds1X2 = dbMatch.odds?.['1X2'] || dbMatch.odds || {}

  return {
    id: dbMatch.id || dbMatch.match_id,
    league: dbMatch.league || 'Unknown League',
    time: dbMatch.time || dbMatch.match_time || '',
    date: dbMatch.date || dbMatch.match_date || '',
    elapsed_minute: null,
    status: dbMatch.status || 'UPCOMING',
    live: false,
    sport: detectSport(dbMatch.league),
    homeTeam: dbMatch.home_team || dbMatch.homeTeam || 'Unknown',
    awayTeam: dbMatch.away_team || dbMatch.awayTeam || 'Unknown',
    currentScore: { home: 0, away: 0 },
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

const transformLiveMatch = (dbMatch) => {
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

const detectSport = (league) => {
  const l = (league || '').toLowerCase()
  if (l.includes('basketball') || l.includes('nba')) return 'basketball'
  if (l.includes('tennis')) return 'tennis'
  return 'football'
}

const HOMEPAGE_FEATURED_LEAGUES = [
  ['serie a', 'italy serie a', 'serie a italy'],
  ['premier league', 'england premier league', 'premier league england'],
  ['la liga', 'spain la liga', 'la liga spain', 'primera division'],
  ['championship', 'england championship', 'championship england', 'efl championship'],
  ['tanzania premier league', 'premier league tanzania', 'tanzania ligi kuu bara', 'ligi kuu bara', 'tanzania mainland premier league', 'nbc premier league'],
  ['south africa premier soccer league', 'south african premier soccer league', 'premier soccer league', 'premier soccer league south africa', 'south africa premier league', 'south africa premier division', 'south african premier division'],
  ['egyptian premier league', 'egypt premier league', 'premier league egypt'],
  ['moroccan botola', 'morocco botola', 'botola pro inwi', 'botola pro'],
  ['nigerian premier football league', 'nigeria premier football league', 'nigeria premier league', 'nigeria npfl', 'npfl']
]
const HOMEPAGE_MATCH_LIMIT = 5
const HOMEPAGE_MATCHES_PER_LEAGUE_LIMIT = 3
const HOMEPAGE_LEAGUE_LIMIT = 3
const LIVE_HOMEPAGE_LIMIT = HOMEPAGE_MATCH_LIMIT

const getHomepageLeaguePriority = (league) => {
  const normalizedLeague = String(league || '')
    .toLowerCase()
    .replace(/[^a-z0-9]+/g, ' ')
    .trim()

  return HOMEPAGE_FEATURED_LEAGUES.findIndex((aliases) => aliases.includes(normalizedLeague))
}

const selectHomepageMatches = (matches) => {
  const candidates = matches
    .map((game, index) => ({
      game,
      index,
      priority: getHomepageLeaguePriority(game.league)
    }))
    .filter(({ game }) => game.sport === 'football')
    .sort((first, second) => {
      if (first.priority >= 0 && second.priority >= 0) {
        return first.priority - second.priority || first.index - second.index
      }
      if (first.priority >= 0) return -1
      if (second.priority >= 0) return 1

      const firstKickoff = `${first.game.date || ''} ${first.game.time || ''}`
      const secondKickoff = `${second.game.date || ''} ${second.game.time || ''}`
      return firstKickoff.localeCompare(secondKickoff) || first.index - second.index
    })

  const selectedMatches = []
  const matchesPerLeague = new Map()

  for (const candidate of candidates) {
    if (selectedMatches.length >= HOMEPAGE_MATCH_LIMIT) break

    const normalizedLeague = String(candidate.game.league || '')
      .toLowerCase()
      .replace(/[^a-z0-9]+/g, ' ')
      .trim()
    const leagueKey = candidate.priority >= 0
      ? `priority:${candidate.priority}`
      : `other:${normalizedLeague}`
    const leagueMatchCount = matchesPerLeague.get(leagueKey) || 0

    if (leagueMatchCount >= HOMEPAGE_MATCHES_PER_LEAGUE_LIMIT) continue
    if (leagueMatchCount === 0 && matchesPerLeague.size >= HOMEPAGE_LEAGUE_LIMIT) continue

    selectedMatches.push(candidate.game)
    matchesPerLeague.set(leagueKey, leagueMatchCount + 1)
  }

  return selectedMatches
}

const selectHomepageUpcomingMatches = (matches) => selectHomepageMatches(matches)
const selectHomepageLiveMatches = (matches) => selectHomepageMatches(matches)

const syncFromStore = () => {
  const mapped = upcomingMatches.value.map(transformMatch)
  allGames.value = mapped
  displayGames.value = selectHomepageUpcomingMatches(mapped)

  const mappedLive = liveMatches.value.map(transformLiveMatch)
  allLiveGames.value = mappedLive
  liveDisplayGames.value = selectHomepageLiveMatches(mappedLive)
}

const loadGames = async (force = false) => {
  const hasCached = upcomingMatches.value.length > 0 || liveMatches.value.length > 0
  if (hasCached) {
    syncFromStore()
    isLoading.value = false
  } else {
    isLoading.value = true
  }

  // Direct fetch - watchers zita-update UI mara kila endpoint inapofika.
  matchStore.fetchAllMatches({ force }).catch((error) => {
    console.error('Error loading games:', error)
    isLoading.value = false
  })
}

// 🔄 SILENT AUTO-REFRESH: Inarefresh data tu (bila skeleton/loading, page haishake)
const refreshDataSilently = async () => {
  try {
    await matchStore.fetchAllMatches({ force: true })
    syncFromStore()
  } catch (err) {
    console.error('Silent refresh error:', err)
  }
}

// LIVE matches zinaonyeshwa JUU, upcoming CHINI
// Onyesha only 5 live matches kwenye homepage
const effectiveLiveGames = computed(() => liveDisplayGames.value)

const showViewAllLive = computed(() => liveDisplayGames.value.length > LIVE_HOMEPAGE_LIMIT)

const totalFootballGamesCount = computed(() => allGames.value.filter((game) => game.sport === 'football').length)
const liveTotalCount = computed(() => allLiveGames.value.length)

watch(upcomingMatches, (newMatches) => {
  const mapped = newMatches.map(transformMatch)
  allGames.value = mapped
  displayGames.value = selectHomepageUpcomingMatches(mapped)
  upcomingLoaded.value = true
  isLoading.value = false
})

watch(liveMatches, (newLiveMatches) => {
  const mapped = newLiveMatches.map(transformLiveMatch)
  allLiveGames.value = mapped
  liveDisplayGames.value = selectHomepageLiveMatches(mapped)
})

const recentWinners = [
  { initials: 'JM', phone: '+255677***123', name: 'James M.', bet: 'Accumulator x8', sport: 'Football', amount: 'TZS 4,200,000', time: '5 min ago', avatarColor: '#F59E0B' },
  { initials: 'AK', phone: '+255712***678', name: 'Amina K.', bet: 'Single bet', sport: 'Tennis', amount: 'TZS 850,000', time: '12 min ago', avatarColor: '#B45309' }
]

// ---- Auto-load booking code from a shared link (?booking=CODE) ----
const loadBookingFromQuery = async () => {
  const code = route.query.booking
  if (!code) return

  let result
  try {
    result = await bookingCodeStore.loadBookingCode(code)
  } catch (e) {
    result = { success: false, message: 'Unable to load this booking code.' }
  }

  if (!result || !result.success) {
    toast.error(result?.message || 'Invalid or expired booking code', { position: 'bottom-right', timeout: 4000 })
    return
  }

  const selections = bookingCodeStore.loadedSelections
  if (selections.length === 0) {
    toast.error('No selections found in this code', { position: 'bottom-right', timeout: 4000 })
    return
  }

  betStore.clearSlip()
  selections.forEach((sel) => betStore.addToSlip(sel))
  toast.success(`💰 ${selections.length} selection(s) loaded to your bet slip!`, { position: 'bottom-right', timeout: 4000 })
}

onMounted(() => {
  loadGames()
  matchStore.initMatchSocket()
  loadBookingFromQuery()

  // 🔄 Auto-refresh kila sekunde 30 (data tu, page haishake)
  autoRefreshTimer = setInterval(() => {
    refreshDataSilently()
  }, 30000)
})

// Ikifika code mpya huku tu tayari tuko kwenye home page
watch(
  () => route.query.booking,
  (code) => {
    if (code) loadBookingFromQuery()
  }
)

onUnmounted(() => {
  if (autoRefreshTimer) {
    clearInterval(autoRefreshTimer)
    autoRefreshTimer = null
  }
  matchStore.disconnectSocket()
})
</script>