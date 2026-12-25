<template>
  <Teleport to="body">
    <div
      class="fixed inset-0 z-[100] flex items-end sm:items-center justify-center p-4"
      role="dialog"
      aria-modal="true"
      aria-labelledby="cashout-title"
    >
      <!-- Backdrop -->
      <div class="absolute inset-0 bg-black/50 backdrop-blur-sm" @click="handleClose"></div>

      <!-- Panel -->
      <div class="relative w-full max-w-md bg-white border border-gray-200 rounded-2xl shadow-2xl overflow-hidden">
        <!-- Header + Stepper -->
        <div class="px-5 pt-5 pb-4 border-b border-gray-200 bg-[#F7FBFD]">
          <div class="flex items-center justify-between gap-3">
            <h3 id="cashout-title" class="text-lg font-bold text-[#173247] flex items-center gap-2.5">
              <span class="w-8 h-8 rounded-lg bg-[#EAF6FB] ring-1 ring-[#B9E0F2] flex items-center justify-center shrink-0">
                <svg class="w-4 h-4 text-[#0878B5]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M12 1v22M17 5H9.5a3.5 3.5 0 000 7h5a3.5 3.5 0 010 7H6"/>
                </svg>
              </span>
              {{ status === 'success' ? 'Cash Out Complete' : 'Request Cash Out' }}
            </h3>
            <button
              v-if="status !== 'success'"
              type="button"
              class="text-gray-400 hover:text-[#173247] transition-colors disabled:opacity-40 disabled:cursor-not-allowed"
              :disabled="processing"
              aria-label="Close cash out"
              @click="handleClose"
            >
              <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/>
              </svg>
            </button>
          </div>

          <!-- Step indicator -->
          <ol class="flex items-center mt-4" aria-label="Cash out progress">
            <li
              v-for="(step, index) in steps"
              :key="step.key"
              class="flex items-center"
              :class="index < steps.length - 1 ? 'flex-1' : ''"
              :aria-current="currentStep === index ? 'step' : undefined"
            >
              <div class="flex items-center gap-2">
                <span
                  class="w-6 h-6 rounded-full flex items-center justify-center text-[11px] font-bold border transition-colors"
                  :class="index < currentStep || status === 'success'
                    ? 'bg-[#168FC4] border-[#168FC4] text-white'
                    : index === currentStep
                      ? 'bg-white border-[#168FC4] text-[#0878B5]'
                      : 'bg-white border-gray-300 text-gray-400'"
                >
                  <svg v-if="index < currentStep || status === 'success'" class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3">
                    <polyline points="20 6 9 17 4 12"/>
                  </svg>
                  <template v-else>{{ index + 1 }}</template>
                </span>
                <span
                  class="text-xs font-semibold"
                  :class="index <= currentStep || status === 'success' ? 'text-[#173247]' : 'text-gray-400'"
                >
                  {{ step.label }}
                </span>
              </div>
              <span
                v-if="index < steps.length - 1"
                class="flex-1 h-px mx-3"
                :class="index < currentStep || status === 'success' ? 'bg-[#168FC4]' : 'bg-gray-300'"
              ></span>
            </li>
          </ol>
        </div>

        <!-- Body -->
        <div class="p-5">
          <!-- Step 1: Review Offer -->
          <template v-if="status === 'offer'">
            <div class="rounded-xl bg-[#EAF6FB] border border-[#B9E0F2] p-4 text-center">
              <p class="text-xs font-semibold uppercase tracking-wider text-[#4B5563]">You will receive</p>
              <p class="text-3xl font-bold text-[#0878B5] mt-1 tabular-nums">TZS {{ formatNumber(offerAmount) }}</p>
              <p class="text-xs text-[#4B5563] mt-1">Final cash out offer</p>
            </div>

            <div class="mt-4 rounded-xl border border-gray-200 divide-y divide-gray-100 text-sm">
              <div v-if="stakeAmount > 0" class="flex items-center justify-between px-4 py-2.5">
                <span class="text-[#4B5563]">Stake</span>
                <span class="font-semibold text-[#173247] tabular-nums">TZS {{ formatNumber(stakeAmount) }}</span>
              </div>
              <div v-if="potentialWinAmount > 0" class="flex items-center justify-between px-4 py-2.5">
                <span class="text-[#4B5563]">Potential Win</span>
                <span class="font-semibold text-[#173247] tabular-nums">TZS {{ formatNumber(potentialWinAmount) }}</span>
              </div>
              <div class="flex items-center justify-between px-4 py-2.5">
                <span class="font-semibold text-[#173247]">Cash Out Now</span>
                <span class="font-bold text-[#0878B5] tabular-nums">TZS {{ formatNumber(offerAmount) }}</span>
              </div>
            </div>

            <div class="mt-4 rounded-xl bg-[#F7FBFD] border border-[#B9E0F2] p-3">
              <p class="text-xs text-[#173247] leading-relaxed">
                Cashing out locks this bet immediately. You will not receive any further winnings if the remaining matches win.
              </p>
            </div>

            <div class="flex gap-3 mt-5">
              <button
                type="button"
                class="flex-1 py-3 rounded-xl bg-gray-100 text-[#4B5563] font-semibold text-sm hover:bg-gray-200 hover:text-[#173247] transition-colors"
                @click="handleClose"
              >
                Cancel
              </button>
              <button
                type="button"
                class="flex-[1.4] py-3 rounded-xl bg-[#168FC4] text-white font-bold text-sm hover:bg-[#0878B5] transition-colors shadow-sm"
                @click="goToConfirm"
              >
                Continue
              </button>
            </div>
          </template>

          <!-- Step 2: Confirm -->
          <template v-else-if="status === 'confirm'">
            <div class="text-center">
              <p class="text-sm text-[#4B5563]">You are about to settle this bet early for</p>
              <p class="text-3xl font-bold text-[#0878B5] mt-1 tabular-nums">TZS {{ formatNumber(offerAmount) }}</p>
            </div>

            <div class="mt-4 rounded-xl bg-[#FEF2F2] border border-[#FECACA] p-3 flex gap-2.5">
              <svg class="w-4 h-4 text-[#DC2626] shrink-0 mt-0.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M10.29 3.86 1.82 18a2 2 0 001.71 3h16.94a2 2 0 001.71-3L13.71 3.86a2 2 0 00-3.42 0z"/>
                <line x1="12" y1="9" x2="12" y2="13"/>
                <line x1="12" y1="17" x2="12.01" y2="17"/>
              </svg>
              <p class="text-xs text-[#991B1B] leading-relaxed">
                This action cannot be undone. Once confirmed, the bet will be closed as <span class="font-bold">CASHED OUT</span> and
                <span class="font-bold">TZS {{ formatNumber(offerAmount) }}</span> will be added to your balance immediately.
              </p>
            </div>

            <p v-if="errorMessage" class="mt-4 rounded-xl bg-[#FEF2F2] border border-[#FECACA] p-3 text-xs text-[#B91C1C] text-center font-medium">
              {{ errorMessage }}
            </p>

            <div class="flex gap-3 mt-5">
              <button
                type="button"
                class="flex-1 py-3 rounded-xl bg-gray-100 text-[#4B5563] font-semibold text-sm hover:bg-gray-200 hover:text-[#173247] transition-colors disabled:opacity-50 disabled:cursor-not-allowed"
                :disabled="processing"
                @click="goBackToOffer"
              >
                Back
              </button>
              <button
                type="button"
                class="flex-[1.4] py-3 rounded-xl bg-[#168FC4] text-white font-bold text-sm flex items-center justify-center gap-2 hover:bg-[#0878B5] transition-colors shadow-sm disabled:opacity-60 disabled:cursor-not-allowed"
                :disabled="processing"
                @click="confirmCashout"
              >
                <svg v-if="processing" class="w-4 h-4 animate-spin" viewBox="0 0 24 24" fill="none">
                  <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"/>
                  <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8z"/>
                </svg>
                <template v-else>Confirm Cash Out</template>
              </button>
            </div>
          </template>

          <!-- Step 3: Success -->
          <template v-else>
            <div class="flex flex-col items-center py-4 text-center">
              <div class="w-16 h-16 rounded-full bg-[#ECFDF5] border border-[#A7F3D0] flex items-center justify-center mb-3">
                <svg class="w-8 h-8 text-[#16A34A]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                  <polyline points="20 6 9 17 4 12"/>
                </svg>
              </div>
              <h4 class="text-lg font-bold text-[#173247]">Cashed Out Successfully!</h4>
              <p class="text-sm text-[#4B5563] mt-1">Amount credited to your balance</p>
              <p class="text-3xl font-bold text-[#0878B5] mt-3 tabular-nums">TZS {{ formatNumber(creditedAmount) }}</p>
            </div>
            <button
              type="button"
              class="w-full py-3 rounded-xl bg-[#168FC4] text-white font-bold text-sm hover:bg-[#0878B5] transition-colors shadow-sm"
              @click="done"
            >
              Done
            </button>
          </template>
        </div>
      </div>
    </div>
  </Teleport>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import { useBetStore } from '../../stores/bet/betStore.js'

const props = defineProps({
  betId: { type: [String, Number], required: true },
  cashoutValue: { type: [Number, String], default: 0 },
  stake: { type: [Number, String], default: 0 },
  potentialWin: { type: [Number, String], default: 0 }
})

const emit = defineEmits(['close', 'cashed-out'])

const betStore = useBetStore()

const processing = ref(false)
const errorMessage = ref('')
const status = ref('offer')
const creditedAmount = ref(0)

const steps = [
  { key: 'offer', label: 'Offer' },
  { key: 'confirm', label: 'Confirm' },
  { key: 'success', label: 'Done' }
]

const currentStep = computed(() => {
  if (status.value === 'success') return 2
  if (status.value === 'confirm') return 1
  return 0
})

const toNumber = (value) => {
  const num = parseFloat(value)
  return Number.isFinite(num) ? num : 0
}

const offerAmount = computed(() => toNumber(props.cashoutValue))
const stakeAmount = computed(() => toNumber(props.stake))
const potentialWinAmount = computed(() => toNumber(props.potentialWin))

const formatNumber = (value) => {
  if (value === undefined || value === null || value === '') return '0.00'
  const num = parseFloat(value)
  if (isNaN(num)) return '0.00'
  return num.toLocaleString('en-US', {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
  })
}

const goToConfirm = () => {
  if (offerAmount.value <= 0) {
    errorMessage.value = 'Cash out is not available for this bet right now.'
    return
  }
  errorMessage.value = ''
  status.value = 'confirm'
}

const goBackToOffer = () => {
  if (processing.value) return
  errorMessage.value = ''
  status.value = 'offer'
}

const confirmCashout = async () => {
  if (processing.value) return
  processing.value = true
  errorMessage.value = ''

  try {
    const result = await betStore.cashoutBet(props.betId)

    if (result.success) {
      const data = result.data || {}
      const returnedAmount = toNumber(data.cashout_amount ?? data.payout)
      creditedAmount.value = returnedAmount > 0 ? returnedAmount : offerAmount.value
      status.value = 'success'
      emit('cashed-out', data)
    } else {
      errorMessage.value = result.message || result.error || 'Cash out failed. Please try again.'
    }
  } catch (err) {
    errorMessage.value = err?.response?.data?.message || err?.message || 'Cash out failed. Please try again.'
  } finally {
    processing.value = false
  }
}

const done = () => {
  emit('close')
}

const handleClose = () => {
  if (processing.value) return
  emit('close')
}

const handleKeydown = (event) => {
  if (event.key === 'Escape') handleClose()
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', handleKeydown)
})

defineExpose({ cashoutValue: props.cashoutValue })
</script>
