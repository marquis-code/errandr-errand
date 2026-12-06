<template>
  <div>
    <!-- Platform Closed Overlay -->
    <ClientOnly>
      <CorePlatformClosed v-if="isPlatformClosed" />
    </ClientOnly>

    <template v-if="!isPlatformClosed">
      <VitePwaManifest />
      <UiToast class="z-[9999999]" />
      <CoreGlobalConfirmModal />
      <CoreNetworkStatusBanner />
      <NuxtLayout class="z-10">
        <NuxtPage class="z-10" />
      </NuxtLayout>

      <!-- Campus switching splash and chooser for dispatch -->
      <ClientOnly>
        <CoreCampusPicker v-if="pickerRequested" @close="closePicker" />
        <CoreCampusSwitchSplash
          v-if="splashTarget"
          :institution="splashTarget"
          @finished="endCampusSwitch"
        />
      </ClientOnly>
      
      <!-- Chat Widget - Bottom Right -->
      <!-- <div class="fixed bottom-6 right-6 z-[999998]">
        <ChatWidget />
      </div> -->
    </template>
    
    <!-- Background Audio - Bottom Left -->
    <!-- <ClientOnly>
      <div class="fixed bottom-6 left-6 z-[999998]">
        <BackgroundAudio src="/audio/ambient-tranquility-serene-soundscapes-365048.mp3" />
      </div>
    </ClientOnly> -->
  </div>
</template>


<script setup lang="ts">
// Global app configuration
import { ref, onMounted } from 'vue'
import { useRealtimeNotifications } from '@/composables/core/useRealtimeNotifications'
import { useAuth } from '@/composables/modules/auth'
import { useUser } from '@/composables/modules/auth/user'
import { useInstitution } from '@/composables/useInstitution'

const isPlatformClosed = ref(false)

const { fetchProfile } = useAuth()
const { token } = useUser()
const { restore, loadInstitutions, pickerRequested, closePicker, splashTarget, endCampusSwitch } = useInstitution()

restore()
loadInstitutions()

useRealtimeNotifications()

// Check platform status
const checkPlatformStatus = async () => {
  try {
    const envApiUrl = import.meta.env?.VITE_API_BASE_URL
    const baseUrl = envApiUrl || 'https://api.erranders.org'
    const cleanBase = baseUrl.replace(/\/api\/v1\/?$/, '').replace(/\/$/, '')
    const res = await $fetch<{ isDispatchAppClosed: boolean; isClosed: boolean }>(`${cleanBase}/api/v1/settings/platform-status/public`)
    isPlatformClosed.value = res?.isDispatchAppClosed ?? res?.isClosed ?? false
  } catch (e) {
    isPlatformClosed.value = false
  }
}

onMounted(() => {
  checkPlatformStatus()
  if (token.value) {
    fetchProfile()
  }
})

useHead({
  title: 'Errandr - Courier Portal',
  htmlAttrs: {
    lang: 'en'
  },
  meta: [
    { charset: 'utf-8' },
    { name: 'viewport', content: 'width=device-width, initial-scale=1' },
    { name: 'format-detection', content: 'telephone=no' }
  ],
  link: [
    { rel: 'icon', type: 'image/x-icon', href: '/favicon.ico' },
    { rel: 'shortcut icon', type: 'image/x-icon', href: '/favicon.ico' },
    { rel: 'apple-touch-icon', sizes: '180x180', href: '/apple-touch-icon.png' },
    { rel: 'icon', type: 'image/png', sizes: '96x96', href: '/favicon-96x96.png' },
    { rel: 'icon', type: 'image/svg+xml', href: '/favicon.svg' }
  ]
})

useSeoMeta({
  title: 'Errandr — Courier Portal',
  ogTitle: 'Errandr — Courier Portal',
  description: 'Errandr Courier Portal. Track your deliveries, manage earnings, and optimize your routes.',
  ogDescription: 'Errandr Courier Portal. Track your deliveries, manage earnings, and optimize your routes.',
  keywords: 'Errandr courier, delivery driver, track earnings, logistics portal, courier management',
  author: 'Errandr Team',
  ogType: 'website',
  ogUrl: 'https://errandr.com/courier',
  ogImage: 'https://errandr.com/og-image.jpg',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Errandr — Courier Portal',
  twitterDescription: 'Errandr Courier Portal. Track your deliveries, manage earnings, and optimize your routes.',
  twitterImage: 'https://errandr.com/og-image.jpg'
})
</script>

<style>
/* Self-hosted variable Plus Jakarta Sans (200–800, upright and italic, latin + latin-ext). */
@font-face {
  font-family: 'Plus Jakarta Sans';
  font-style: normal;
  font-weight: 200 800;
  font-display: swap;
  src: url('/fonts/pjs-latin.woff2') format('woff2');
  unicode-range: U+0000-00FF, U+0131, U+0152-0153, U+02BB-02BC, U+02C6, U+02DA, U+02DC, U+0304, U+0308, U+0329, U+2000-206F, U+20AC, U+2122, U+2191, U+2193, U+2212, U+2215, U+25A0, U+25CF, U+2665, U+2666, U+2705, U+2713, U+2717, U+FEFF, U+FFFD;
}
@font-face {
  font-family: 'Plus Jakarta Sans';
  font-style: normal;
  font-weight: 200 800;
  font-display: swap;
  src: url('/fonts/pjs-latin-ext.woff2') format('woff2');
  unicode-range: U+0100-02BA, U+02BD-02C5, U+02C7-02CC, U+02CE-02D7, U+02DD-02FF, U+0304, U+0308, U+0329, U+1D00-1DBF, U+1E00-1E9F, U+1EF2-1EFF, U+2020, U+20A0-20AB, U+20AD-20C0, U+2113, U+2C60-2C7F, U+A720-A7FF;
}
@font-face {
  font-family: 'Plus Jakarta Sans';
  font-style: italic;
  font-weight: 200 800;
  font-display: swap;
  src: url('/fonts/pjs-latin-italic.woff2') format('woff2');
}
@font-face {
  font-family: 'Plus Jakarta Sans';
  font-style: italic;
  font-weight: 200 800;
  font-display: swap;
  src: url('/fonts/pjs-latin-ext-italic.woff2') format('woff2');
}

:root { --font-sans: 'Plus Jakarta Sans', ui-sans-serif, system-ui, -apple-system, 'Segoe UI', sans-serif; }

html, body, #__nuxt, button, input, select, textarea, h1, h2, h3, h4, label, .btn, .font-sans {
  font-family: 'Plus Jakarta Sans', ui-sans-serif, system-ui, -apple-system, 'Segoe UI', sans-serif !important;
  font-optical-sizing: auto;
}
</style>
