<template>
  <div class="relative">
    <!-- Navigation Progress Indicator -->
    <div class="nav-progress" :style="{ transform: 'scaleX(' + scrollProgress / 100 + ')' }"></div>

    <!-- Hero Section with Background Video -->
    <section class="relative min-h-screen flex items-center justify-center overflow-hidden -mt-[120px]">
      <!-- Background Video -->
      <video
        ref="heroVideo"
        autoplay
        muted
        loop
        playsinline
        preload="metadata"
        :poster="heroPoster"
        class="absolute inset-0 w-full h-full object-cover object-center"
        @loadeddata="onVideoLoaded"
      >
        <source src="https://res.cloudinary.com/doellzqg2/video/upload/f_auto,q_auto,w_1280/hero-video_1_joqnej.mp4" type="video/mp4">
        <img :src="heroPoster" alt="Daffodil Studios" class="w-full h-full object-cover object-center blur-sm">
      </video>

      <!-- Cinematic Overlay -->
      <div class="absolute inset-0 bg-gradient-to-b from-black/60 via-black/40 to-black/75"></div>

      <!-- Film Grain Texture -->
      <div class="absolute inset-0 opacity-[0.04] pointer-events-none film-grain"></div>

      <!-- Floating particles (desktop only) -->
      <div class="absolute inset-0 overflow-hidden hidden md:block">
        <div class="absolute top-20 left-20 w-1.5 h-1.5 bg-gray-400/20 rounded-full float-animation"></div>
        <div class="absolute top-40 right-32 w-1 h-1 bg-gray-300/25 rounded-full float-animation delay-2s"></div>
        <div class="absolute bottom-32 left-1/4 w-1 h-1 bg-gray-400/15 rounded-full float-animation delay-4s"></div>
        <div class="absolute top-1/3 right-1/4 w-1 h-1 bg-gray-300/30 rounded-full float-animation delay-1s"></div>
      </div>

      <!-- Bottom fade into next section -->
      <div class="absolute bottom-0 left-0 right-0 h-40 bg-gradient-to-b from-transparent to-[#060810] pointer-events-none"></div>

      <!-- Hero Content -->
      <div class="relative z-10 text-center text-white px-4 sm:px-6 py-16">
        <h1 class="text-3xl sm:text-4xl md:text-5xl lg:text-6xl font-bold mb-4 leading-tight">
          <span class="text-brand-gradient typewriter-text">{{ typedText }}</span>
          <span class="typewriter-cursor" :class="{ blinking: typingComplete && !typingDone, done: typingDone }">|</span>
        </h1>
        <!-- Branded divider -->
        <div class="w-14 h-px bg-brand-yellow/60 mx-auto mb-5 opacity-0 fade-in-delay" style="animation-delay: 1.7s;"></div>
        <p class="text-base sm:text-lg md:text-xl mb-6 max-w-2xl mx-auto leading-relaxed opacity-0 fade-in-delay px-4">
          Where stories come to life through the art of cinema. We create compelling narratives
          that inspire, entertain, and connect audiences across the globe.
        </p>
        <!-- Annual Report 2026 Highlight -->
        <div class="mb-6 opacity-0 fade-in-delay px-4" style="animation-delay: 2.3s;">
          <a
            :href="reportUrl"
            aria-haspopup="dialog"
            class="inline-flex items-center gap-2.5 sm:gap-3 px-4 sm:px-5 py-2.5 rounded-full bg-[#171308]/95 hover:bg-[#241D0B] border border-brand-yellow/75 hover:border-brand-yellow backdrop-blur-md shadow-[0_10px_30px_rgba(0,0,0,0.75),0_0_24px_rgba(253,185,19,0.28)] hover:shadow-[0_10px_32px_rgba(0,0,0,0.8),0_0_36px_rgba(253,185,19,0.45)] transition-all duration-300 transform hover:scale-[1.03] group min-h-[44px]"
            @click.prevent="openReport"
          >
            <span class="inline-flex items-center gap-1.5 rounded-full bg-brand-yellow px-2.5 py-0.5 text-[11px] font-extrabold uppercase tracking-wider text-gray-950 shrink-0">
              <span class="w-1.5 h-1.5 rounded-full bg-gray-950 animate-pulse" aria-hidden="true"></span>
              2026
            </span>
            <span class="text-xs sm:text-sm font-bold tracking-wide text-white">
              Annual Report
            </span>
            <span class="text-white/35" aria-hidden="true">·</span>
            <span class="text-xs sm:text-sm font-semibold text-brand-yellow group-hover:text-brand-yellow-light transition-colors">
              Read Report
            </span>
            <svg class="w-4 h-4 text-brand-yellow transition-transform duration-300 group-hover:translate-x-0.5 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24" aria-hidden="true">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M9 5l7 7-7 7"/>
            </svg>
          </a>
        </div>
        <div class="flex flex-col sm:flex-row gap-3 sm:space-x-3 justify-center opacity-0 fade-in-delay-2 px-4">
          <UiActionButton
            to="/movies"
            text="Saffron Kingdom"
            variant="gradient"
            size="md"
            class="min-h-[44px]"
          />
          <UiActionButton
            to="/about"
            text="Our Story"
            variant="outline"
            size="md"
            class="min-h-[44px]"
          />
        </div>
      </div>
    </section>

    <!-- Streaming Spotlight — Watermelon+ -->
    <section class="streaming-band relative overflow-hidden py-16 sm:py-24">
      <!-- Film Grain Texture -->
      <div class="absolute inset-0 opacity-[0.04] pointer-events-none film-grain"></div>

      <div class="container mx-auto px-4 relative z-10">
        <!-- Heads both this section and the film details below it -->
        <UiSectionHeader
          title="Saffron Kingdom Film"
          size="lg"
        />

        <div class="flex flex-col xl:flex-row items-center gap-12 xl:gap-16">
          <!-- Key Art — same footprint as the Featured Movie poster below -->
          <div class="xl:w-5/12 w-full max-w-xs sm:max-w-sm md:max-w-md xl:max-w-none mx-auto">
            <a
              :href="watermelonUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="block relative rounded-2xl overflow-hidden streaming-poster group"
              aria-label="Stream Saffron Kingdom on Watermelon+"
            >
              <img
                :src="heroPoster"
                alt="Saffron Kingdom key art"
                class="w-full h-auto aspect-[2/3] object-cover transition-transform duration-500 group-hover:scale-105"
                loading="lazy"
              >
              <!-- Billing block, matching the lockup on the film's key art -->
              <div class="absolute inset-x-0 bottom-0 streaming-poster-caption px-5 sm:px-7 pt-16 pb-5 sm:pb-7 text-center">
                <div class="flex items-center gap-3 mb-2">
                  <div class="streaming-rule flex-1"></div>
                  <p class="text-[0.65rem] sm:text-xs font-bold text-white uppercase tracking-[0.22em] whitespace-nowrap">
                    Now Streaming On
                  </p>
                  <div class="streaming-rule flex-1"></div>
                </div>
                <p class="text-2xl sm:text-3xl lg:text-4xl font-black text-brand-yellow uppercase tracking-tight leading-none mb-3">
                  Watermelon+
                </p>
                <div class="streaming-rule mb-2.5"></div>
                <p class="text-[0.6rem] sm:text-[0.7rem] font-bold text-white/90 uppercase tracking-[0.1em] leading-snug">
                  Available in 175+ countries, including Kashmir
                </p>
                <div class="streaming-rule mt-2.5"></div>
              </div>
            </a>
          </div>

          <!-- Announcement -->
          <div class="xl:w-7/12 w-full text-center xl:text-left">
            <div class="inline-flex items-center gap-2 mb-5">
              <span class="now-screening-dot" aria-hidden="true"></span>
              <span class="text-xs font-bold text-brand-yellow uppercase tracking-[0.2em]">Now Streaming</span>
            </div>

            <h2 class="text-3xl sm:text-4xl lg:text-5xl font-bold text-white leading-tight mb-5">
              Watch <span class="text-brand-gradient">Saffron Kingdom</span><br class="hidden sm:block">
              on Watermelon+
            </h2>

            <p class="text-base sm:text-lg text-gray-300 leading-relaxed max-w-2xl mx-auto xl:mx-0 mb-8">
              After a festival run across more than six countries, Saffron Kingdom is now
              streaming worldwide on Watermelon+, the Palestinian-owned home of
              <em>The Voice of Hind Rajab</em> and <em>Once Upon a Time in Gaza</em>.
            </p>

            <div class="flex flex-col sm:flex-row gap-4 justify-center xl:justify-start">
              <UiActionButton
                text="Stream on Watermelon+"
                :href="watermelonUrl"
                target="_blank"
                rel="noopener noreferrer"
                variant="gradient"
                size="lg"
              >
                <template #icon-left>
                  <svg class="w-5 h-5 mr-2.5" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M8 5.14v14l11-7-11-7z"/>
                  </svg>
                </template>
              </UiActionButton>
              <UiActionButton
                text="About the Film"
                to="/movies"
                variant="outline"
                size="lg"
              />
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Featured Movie Section — mirrored against the streaming section above -->
    <UiBackgroundPattern>
      <div class="flex flex-col xl:flex-row-reverse items-center gap-12 xl:gap-16">
        <!-- Movie Poster -->
        <div class="xl:w-5/12 w-full max-w-xs sm:max-w-sm md:max-w-md xl:max-w-none mx-auto">
          <div class="relative group">
            <div class="relative overflow-hidden rounded-2xl shadow-cinematic">
              <img
                :src="heroPoster"
                alt="Saffron Kingdom Movie Poster"
                class="w-full h-auto aspect-[2/3] object-cover"
                loading="lazy"
              >
              <div class="hover-overlay-dark"></div>
              <div class="hover-overlay-brand"></div>
            </div>
            <!-- Decorative glow -->
            <div class="absolute -top-4 -right-4 w-20 h-20 bg-brand-gradient-br rounded-full opacity-20 blur-xl"></div>
            <div class="absolute -bottom-6 -left-6 w-32 h-32 bg-brand-gradient-tr rounded-full opacity-10 blur-2xl"></div>
          </div>
        </div>

        <!-- Movie Details — glass panel -->
        <div class="xl:w-7/12 w-full">
          <div class="glass-panel p-8 rounded-2xl space-y-7">
            <!-- Duration badge -->
            <div class="flex items-center space-x-2 text-gray-400">
              <svg class="w-5 h-5 text-brand-yellow" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
              </svg>
              <span class="text-sm font-semibold tracking-wide">122 minutes</span>
            </div>

            <!-- Description -->
            <p class="text-lg text-gray-300 leading-relaxed">
              Saffron Kingdom is currently being showcased across North America, Europe, and select international venues. Audiences everywhere are experiencing the untold story of Kashmir — a tale of erasure, exile, and resilience. Join us for a screening near you.
            </p>

            <!-- Movie Details Grid -->
            <div class="grid grid-cols-2 gap-x-8 gap-y-5 py-6 border-t border-b border-white/[0.08]">
              <div>
                <span class="text-xs font-bold text-gray-500 uppercase tracking-widest">Director</span>
                <p class="text-base font-semibold text-white mt-1.5">Arfat Sheikh</p>
              </div>
              <div>
                <span class="text-xs font-bold text-gray-500 uppercase tracking-widest">Release Year</span>
                <p class="text-base font-semibold text-white mt-1.5">2025</p>
              </div>
              <div>
                <span class="text-xs font-bold text-gray-500 uppercase tracking-widest">Language</span>
                <p class="text-base font-semibold text-white mt-1.5">English</p>
              </div>
              <div>
                <span class="text-xs font-bold text-gray-500 uppercase tracking-widest">Awards</span>
                <p class="text-base font-semibold text-brand-yellow mt-1.5">12 Film Festival Wins</p>
              </div>
            </div>

            <!-- Genre Tags -->
            <div class="flex flex-wrap gap-3">
              <span class="tag-drama">Drama</span>
              <span class="tag-tragedy">Tragedy</span>
              <span class="tag-indie">Indie</span>
            </div>

            <!-- Action Buttons -->
            <div class="flex flex-col sm:flex-row gap-4 pt-2">
              <UiActionButton
                text="View Screenings"
                to="/screenings"
                variant="gradient"
                size="lg"
              >
                <template #icon-left>
                  <svg class="w-5 h-5 mr-2.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 5v2m0 4v2m0 4v2M5 5a2 2 0 00-2 2v3a2 2 0 110 4v3a2 2 0 002 2h14a2 2 0 002-2v-3a2 2 0 110-4V7a2 2 0 00-2-2H5z"/>
                  </svg>
                </template>
              </UiActionButton>
              <UiActionButton
                text="Watch Trailer"
                to="/movies"
                variant="outline"
                size="lg"
              >
                <template #icon-left>
                  <svg class="w-5 h-5 mr-2.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z"/>
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                  </svg>
                </template>
              </UiActionButton>
            </div>
          </div>
        </div>
      </div>
    </UiBackgroundPattern>

    <!-- Services Section -->
    <UiBackgroundPattern>
      <UiSectionHeader
        title="What We Do"
        subtitle="From concept to screen, we provide comprehensive film production services that bring your vision to life."
      />

      <!-- Services Grid -->
      <div class="grid md:grid-cols-3 gap-8 mb-12">
        <CardService variant="primary">
          <template #icon>
            <svg class="w-10 h-10 text-gray-900" fill="none" stroke="currentColor" viewBox="0 0 24 24" stroke-width="2.5">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z"></path>
            </svg>
          </template>
          <template #title>Film Production</template>
          <template #description>Complete film production from pre-production planning to post-production excellence.</template>
        </CardService>

        <CardService variant="secondary">
          <template #icon>
            <svg class="w-10 h-10 text-gray-900" fill="none" stroke="currentColor" viewBox="0 0 24 24" stroke-width="2.5">
              <path stroke-linecap="round" stroke-linejoin="round" d="M11 5.882V19.24a1.76 1.76 0 01-3.417.592l-2.147-6.15M18 13a3 3 0 100-6M5.436 13.683A4.001 4.001 0 017 6h1.832c4.1 0 7.625-1.234 9.168-3v14c-1.543-1.766-5.067-3-9.168-3H7a3.988 3.988 0 01-1.564-.317z"></path>
            </svg>
          </template>
          <template #title>Creative Direction</template>
          <template #description>Innovative storytelling and creative direction that captivates audiences worldwide.</template>
        </CardService>

        <CardService variant="tertiary">
          <template #icon>
            <svg class="w-10 h-10 text-gray-900" fill="none" stroke="currentColor" viewBox="0 0 24 24" stroke-width="2.5">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z"></path>
            </svg>
          </template>
          <template #title>Distribution</template>
          <template #description>Strategic distribution and marketing to ensure your film reaches the right audience.</template>
        </CardService>
      </div>

      <!-- Call to Action -->
      <div class="text-center">
        <UiActionButton
          to="/about"
          variant="primary"
          size="lg"
          text="Learn More About Us"
        >
          <template #icon-right>
            <svg class="w-5 h-5 ml-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
            </svg>
          </template>
        </UiActionButton>
      </div>
    </UiBackgroundPattern>
  </div>
</template>

<script setup lang="ts">
import heroPoster from '@/assets/images/pages/home/movie-poster.jpg'

const watermelonUrl = 'https://www.watermelonplus.com/saffron-kingdom'

const { reportUrl, openReport } = useAnnualReport()
const { scrollProgress } = useScrollProgress()

const heroVideo = ref<HTMLVideoElement | null>(null)

const onVideoLoaded = () => {
  if (heroVideo.value) {
    heroVideo.value.play().catch(() => {
      // Autoplay was prevented, video will show poster instead
    })
  }
}

// Typewriter
const typedText = ref('')
const typingComplete = ref(false)
const typingDone = ref(false)
const fullText = 'Daffodil Studios'

onMounted(() => {
  if (heroVideo.value && heroVideo.value.readyState >= 3) {
    onVideoLoaded()
  }

  let i = 0
  const type = () => {
    if (i < fullText.length) {
      typedText.value += fullText[i]
      i++
      // Variable speed: slightly faster on spaces, natural variance otherwise
      const delay = fullText[i - 1] === ' ' ? 120 : 65 + Math.random() * 55
      setTimeout(type, delay)
    } else {
      typingComplete.value = true
      setTimeout(() => { typingDone.value = true }, 1500)
    }
  }
  setTimeout(type, 300)
})

useHead({
  title: 'Daffodil Studios - Home',
  link: [
    { rel: 'preload', as: 'image', href: heroPoster, fetchpriority: 'high' }
  ],
  meta: [
    {
      name: 'description',
      content: 'Daffodil Studios creates powerful documentary films. Saffron Kingdom is now streaming on Watermelon+ in 175+ countries, including Kashmir.'
    },
    {
      property: 'og:title',
      content: 'Daffodil Studios - Home'
    },
    {
      property: 'og:description',
      content: 'Saffron Kingdom is now streaming on Watermelon+. Explore award-winning filmmaking from Daffodil Studios.'
    }
  ]
})
</script>
