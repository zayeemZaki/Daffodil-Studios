<template>
  <div class="flex flex-col min-h-screen bg-[#060810] relative">
    <!-- Aurora background -->
    <div class="fixed inset-0 pointer-events-none overflow-hidden">
      <div class="aurora-orb aurora-orb-gold"></div>
      <div class="aurora-orb aurora-orb-amber"></div>
      <div class="aurora-orb aurora-orb-indigo"></div>
    </div>
    <!-- Header Component -->
    <LayoutHeader @open-report="openReport" />

    <!-- Annual report announcement banner -->
    <div class="now-screening-banner">
      <a :href="reportUrl" class="now-screening-link" aria-haspopup="dialog" @click.prevent="openReport">
        <span class="now-screening-dot" aria-hidden="true"></span>
        <span class="now-screening-text">
          <span class="font-black tracking-wide">Daffodil Studios</span>
          <span class="mx-2 hidden opacity-40 sm:inline">—</span>
          <span>Annual Report 2026 is available</span>
        </span>
        <svg class="now-screening-arrow" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M9 5l7 7-7 7"/>
        </svg>
      </a>
    </div>

    <dialog
      ref="reportDialog"
      aria-labelledby="report-title"
      class="report-dialog m-auto w-[96vw] max-w-5xl overflow-hidden rounded-xl border border-white/15 bg-gray-950 text-white shadow-2xl backdrop:bg-black/80"
      @click.self="closeReport"
      @close="closeReport"
    >
      <div class="flex h-full flex-col">
        <div class="flex flex-wrap items-center gap-x-4 gap-y-1 px-4 py-2">
          <h2 id="report-title" class="mr-auto font-bold">Annual Report 2026</h2>
          <a :href="reportUrl" target="_blank" rel="noopener" class="text-sm text-brand-yellow underline">Open PDF in new tab</a>
          <button autofocus type="button" aria-label="Close annual report" class="min-h-[44px] min-w-[44px] text-2xl" @click="closeReport">×</button>
        </div>
        <iframe v-if="isReportOpen" :src="reportUrl" title="Daffodil Studios Annual Report 2026" class="min-h-0 w-full flex-1 bg-white"></iframe>
      </div>
    </dialog>

    <!-- Floating Donate Button -->
    <FloatingDonateButton />

    <!-- Page content will be injected here -->
    <!-- mt accounts for fixed header (88px) + now-screening banner (~32px) -->
    <main class="flex-grow mt-[124px] sm:mt-[120px]">
      <slot />
    </main>

    <!-- Footer Component -->
    <LayoutFooter />

  </div>
</template>

<script setup lang="ts">
const { reportUrl, isReportOpen, openReport, closeReport } = useAnnualReport()
const reportDialog = ref<HTMLDialogElement | null>(null)

watch(isReportOpen, (open) => {
  if (open) {
    if (!reportDialog.value?.open) {
      reportDialog.value?.showModal()
    }
  } else if (reportDialog.value?.open) {
    reportDialog.value.close()
  }
})

onBeforeUnmount(() => {
  closeReport()
})
</script>

<style scoped>
.report-dialog {
  height: 90vh;
  height: 90dvh;
}
</style>
