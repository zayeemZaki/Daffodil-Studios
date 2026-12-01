<template>
  <header class="fixed top-0 left-0 right-0 bg-black/40 backdrop-blur-2xl border-b border-white/[0.06]" style="z-index: 10000;">
    <nav class="container mx-auto px-6 sm:px-8 h-[72px] sm:h-[88px] flex justify-between items-center">
      <!-- Logo -->
      <NuxtLink 
        to="/" 
        class="flex items-center space-x-2 text-xl font-bold text-white hover:text-gray-300 transition-all duration-300 transform hover:scale-105"
      >
        <div class="relative">
          <img src="/logo.webp" alt="Daffodil Studios Logo" class="h-10 sm:h-12 w-auto filter drop-shadow-lg">
          <div class="absolute inset-0 bg-white opacity-0 hover:opacity-20 rounded-full transition-opacity duration-300"></div>
        </div>
      </NuxtLink>
      
      <!-- Navigation Links - Desktop -->
      <ul class="hidden lg:flex space-x-8 items-center">
        <li v-for="item in navItems" :key="item.to">
          <NuxtLink 
            :to="item.to" 
            class="relative text-base text-gray-300 hover:text-brand-yellow font-semibold transition-all duration-300 group"
          >
            {{ item.label }}
            <span class="nav-underline"></span>
          </NuxtLink>
        </li>
      </ul>

      <!-- Action Buttons -->
      <div class="flex items-center space-x-2 sm:space-x-3">
        <div
          ref="reportMenu"
          class="relative"
          @pointerenter="onReportHover($event, true)"
          @pointerleave="onReportHover($event, false)"
          @focusout="onReportFocusOut"
          @keydown.esc.stop="closeReportMenu"
        >
          <button
            ref="reportButton"
            type="button"
            class="flex min-h-[44px] items-center gap-1.5 px-2 text-sm font-semibold text-gray-300 hover:text-brand-yellow"
            aria-controls="annual-report-options"
            :aria-expanded="showReports"
            @click="toggleReports"
          >
            Annual Report
            <span aria-hidden="true" class="text-brand-yellow">▾</span>
          </button>
          <div v-show="showReports" id="annual-report-options" class="absolute right-0 top-full w-48 rounded-lg border border-white/10 bg-gray-950 p-1 shadow-xl">
            <button type="button" class="w-full rounded-md px-3 py-3 text-left text-sm font-semibold text-gray-200 hover:bg-white/10 hover:text-brand-yellow" @click="openReport">
              Annual Report 2026
            </button>
          </div>
        </div>
        <NuxtLink
          to="/about?subject=screening-request#request-screening"
          class="hidden lg:inline-flex items-center justify-center px-4 py-2 rounded-lg text-sm font-bold text-brand-yellow border-2 border-brand-yellow hover:bg-brand-yellow hover:text-gray-900 transition-all duration-300"
        >
          Request Screening
        </NuxtLink>
        <NuxtLink
          to="/donate"
          class="hidden lg:inline-flex items-center justify-center px-4 py-2 rounded-lg text-sm font-bold bg-gradient-to-br from-brand-yellow via-brand-yellow-light to-brand-yellow text-gray-900 hover:shadow-glow-yellow transition-all duration-300"
        >
          Donate
        </NuxtLink>
        <!-- Mobile Menu Button -->
        <button 
          @click="showReports = false; showMobileMenu = !showMobileMenu"
          class="lg:hidden text-gray-300 p-2 rounded-lg active:bg-gray-700 active:bg-opacity-50 transition-colors duration-200 min-w-[44px] min-h-[44px] flex items-center justify-center"
          aria-label="Toggle mobile menu"
        >
          <svg v-if="!showMobileMenu" class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M4 6h16M4 12h16M4 18h16"></path>
          </svg>
          <svg v-else class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M6 18L18 6M6 6l12 12"></path>
          </svg>
        </button>
      </div>
    </nav>

    <!-- Mobile Menu -->
    <Transition
      enter-active-class="transition-all duration-300 ease-out"
      enter-from-class="opacity-0 -translate-y-2"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition-all duration-200 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-2"
    >
      <div v-if="showMobileMenu" class="lg:hidden bg-black/60 backdrop-blur-2xl border-t border-white/[0.06]">
        <ul class="container mx-auto px-4 py-3 space-y-1">
          <li v-for="item in navItems" :key="item.to">
            <NuxtLink 
              :to="item.to" 
              @click="showMobileMenu = false"
              class="block text-sm text-gray-300 font-semibold py-3 px-3 rounded-lg active:bg-gray-700 active:bg-opacity-50 transition-colors duration-200 min-h-[48px] flex items-center"
            >
              {{ item.label }}
            </NuxtLink>
          </li>
          <li class="pt-1">
            <NuxtLink
              to="/about?subject=screening-request#request-screening"
              @click="showMobileMenu = false"
              class="block text-sm text-brand-yellow font-semibold py-3 px-3 rounded-lg border border-brand-yellow/70 active:bg-brand-yellow/10 transition-colors duration-200 min-h-[48px] flex items-center justify-center"
            >
              Request Screening
            </NuxtLink>
          </li>
          <li>
            <NuxtLink
              to="/donate"
              @click="showMobileMenu = false"
              class="block text-sm text-gray-900 font-semibold py-3 px-3 rounded-lg bg-gradient-to-br from-brand-yellow via-brand-yellow-light to-brand-yellow transition-all duration-200 min-h-[48px] flex items-center justify-center"
            >
              Donate
            </NuxtLink>
          </li>
        </ul>
      </div>
    </Transition>
  </header>
</template>

<script setup lang="ts">
import { navItems } from '~/utils/navItems'

const emit = defineEmits<{ (event: 'open-report'): void }>()
const showMobileMenu = ref(false)
const showReports = ref(false)
const reportMenu = ref<HTMLElement | null>(null)
const reportButton = ref<HTMLButtonElement | null>(null)

function onReportHover(event: PointerEvent, open: boolean) {
  if (event.pointerType === 'mouse') showReports.value = open
}

function toggleReports(event: MouseEvent) {
  showMobileMenu.value = false
  const mouseClick = event.detail > 0 && window.matchMedia('(hover: hover)').matches
  showReports.value = mouseClick || !showReports.value
}

function onReportFocusOut(event: FocusEvent) {
  if (!reportMenu.value?.contains(event.relatedTarget as Node | null)) showReports.value = false
}

function closeReportMenu() {
  showReports.value = false
  reportButton.value?.focus()
}

function openReport() {
  closeReportMenu()
  showMobileMenu.value = false
  emit('open-report')
}

function onOutsidePress(event: PointerEvent) {
  if (!reportMenu.value?.contains(event.target as Node)) showReports.value = false
}

onMounted(() => document.addEventListener('pointerdown', onOutsidePress))
onBeforeUnmount(() => document.removeEventListener('pointerdown', onOutsidePress))
</script>

<style scoped>
.nav-underline {
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 0;
  height: 2px;
  background: linear-gradient(90deg, #FDB913, #FDC94A);
  transition: width 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.group:hover .nav-underline {
  width: 100%;
}
</style>
