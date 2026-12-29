<template>
    <div class="prime-auth-layout min-h-screen bg-[#1A1A1A] flex">
  
      <!-- Left: Branding panel (desktop only) -->
      <div class="hidden lg:flex lg:w-1/2 xl:w-[55%] relative overflow-hidden flex-col">
  
        <!-- Background gradient + pattern -->
        <div class="absolute inset-0 bg-gradient-to-br from-[#1F2A33] via-[#1A1A1A] to-[#16222B]" />
        <div class="absolute inset-0 bg-[url('data:image/svg+xml,%3Csvg width=%2260%22 height=%2260%22 viewBox=%220 0 60 60%22 xmlns=%22http://www.w3.org/2000/svg%22%3E%3Cg fill=%22none%22 fill-rule=%22evenodd%22%3E%3Cg fill=%22%23168FC4%22 fill-opacity=%220.05%22%3E%3Cpath d=%22M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z%22/%3E%3C/g%3E%3C/g%3E%3C/svg%3E')]" />
  
        <!-- Red glow -->
        <div class="absolute top-1/3 left-1/4 w-96 h-96 rounded-full bg-[#35B8EA]/20 blur-[120px] pointer-events-none" />
        <div class="absolute bottom-1/4 right-1/4 w-64 h-64 rounded-full bg-[#168FC4]/10 blur-[80px] pointer-events-none" />
  
        <!-- Content -->
        <div class="relative z-10 flex flex-col h-full px-12 py-10">
  
          <!-- Logo -->
          <RouterLink to="/" class="flex items-center gap-3 select-none w-fit">
            <img src="/prime1bet-mark.svg" alt="" aria-hidden="true" class="w-10 h-10 rounded-xl" />
            <span class="font-bold text-2xl tracking-tight">
              <span class="text-[#173247]">Prime</span><span class="text-[#168FC4]">1Bet</span>
            </span>
          </RouterLink>
  
          <!-- Center: Hero text -->
          <div class="flex-1 flex flex-col justify-center">
            <div class="mb-6">
              <span class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-[#168FC4]/10 border border-[#168FC4]/20 text-[#0878B5] text-xs font-semibold mb-6">
                <span class="w-1.5 h-1.5 rounded-full bg-[#168FC4] animate-pulse" />
                Live Betting Available
              </span>
            </div>
  
            <h1 class="text-5xl xl:text-6xl font-bold text-[#173247] leading-tight mb-4">
              Bet Smart,<br>
              <span class="text-transparent bg-clip-text bg-gradient-to-r from-[#35B8EA] to-[#0878B5]">
                Win Big.
              </span>
            </h1>
  
            <p class="text-[#606060] text-lg leading-relaxed max-w-md">
              Live sports, real-time odds, and local payment options in one place.
            </p>
  
            <!-- Stats -->
            <div class="grid grid-cols-3 gap-4 mt-10">
              <div
                v-for="stat in stats"
                :key="stat.label"
                class="bg-white/80 backdrop-blur border border-[#D8EAF2] rounded-[14px] p-4 shadow-sm"
              >
                <p class="text-2xl font-bold text-[#173247]">{{ stat.value }}</p>
                <p class="text-xs text-[#606060] mt-1">{{ stat.label }}</p>
              </div>
            </div>
          </div>
  
          <!-- Bottom: Testimonial -->
          <div class="bg-white/80 border border-[#D8EAF2] rounded-[16px] p-5 shadow-sm">
            <div class="flex items-center gap-3 mb-3">
              <div class="flex -space-x-2">
                <div
                  v-for="(color, i) in ['#35B8EA', '#168FC4', '#0878B5']"
                  :key="i"
                  class="w-8 h-8 rounded-full border-2 border-white flex items-center justify-center text-xs font-bold text-white"
                  :style="{ background: color }"
                >
                  {{ ['JD', 'AM', 'SK'][i] }}
                </div>
              </div>
              <div class="flex gap-0.5">
                <svg v-for="i in 5" :key="i" class="w-3.5 h-3.5 text-[#168FC4]" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/>
                </svg>
              </div>
            </div>
            <p class="text-sm text-[#64748B] leading-relaxed italic">
              "Prime1Bet imenirahisishia kufuatilia mechi na kusimamia dau langu."
            </p>
            <p class="text-xs text-[#606060] mt-2">— James D., Dar es Salaam</p>
          </div>
  
        </div>
      </div>
  
      <!-- Right: Auth form -->
      <div class="flex-1 flex flex-col items-center justify-center px-5 py-10 relative bg-gradient-to-br from-[#1A1A1A] via-[#1C1C1C] to-[#141414]">
  
        <!-- Mobile logo -->
        <RouterLink to="/" class="flex items-center gap-2.5 mb-8 lg:hidden select-none">
          <img src="/prime1bet-mark.svg" alt="" aria-hidden="true" class="w-9 h-9 rounded-lg" />
          <span class="font-bold text-xl">
            <span class="text-[#173247]">Prime</span><span class="text-[#168FC4]">1Bet</span>
          </span>
        </RouterLink>
  
        <!-- Form slot -->
        <div class="w-full max-w-md">
          <RouterView />
        </div>
  
        <!-- Terms -->
        <p class="mt-8 text-xs text-[#606060] text-center max-w-xs leading-relaxed">
          By continuing you agree to our
          <a href="#" class="text-[#168FC4] hover:underline">Terms of Service</a> and
          <a href="#" class="text-[#168FC4] hover:underline">Privacy Policy</a>.
          Must be 18+ to bet.
        </p>
      </div>
  
    </div>
  </template>
  
  <script setup>
  import { RouterLink, RouterView } from 'vue-router'
  
  const stats = [
    { value: '2M+',   label: 'Active Users' },
    { value: '500K+', label: 'Bets Daily' },
    { value: '24/7', label: 'Live Markets' },
  ]
  </script>