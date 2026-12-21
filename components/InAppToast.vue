<template>
  <ClientOnly>
    <Teleport to="body">
      <TransitionGroup name="toast" tag="div" class="inapp-toast-shelf" aria-live="polite">
        <div
          v-for="toast in activeToasts"
          :key="toast.id"
          class="inapp-toast"
          :class="toastTone(toast.type)"
          :style="{ '--toast-duration': `${toast.duration || 8000}ms` }"
          :role="toast.type === 'NEW_ORDER_AVAILABLE' ? 'alert' : 'status'"
          @mouseenter="pauseDismiss(toast.id)"
          @mouseleave="resumeDismiss(toast.id)"
        >
          <span class="inapp-halo" aria-hidden="true" />

          <div class="inapp-main">
            <span class="inapp-icon">
              <component :is="toastIcon(toast.type)" :size="18" />
            </span>

            <div class="inapp-copy">
              <p class="inapp-title">{{ toast.title }}</p>
              <p class="inapp-body">{{ toast.body }}</p>

              <div
                v-if="toast.type === 'NEW_ORDER_AVAILABLE' && toast.data?.erranderShare"
                class="inapp-earnings"
              >
                <span class="inapp-earnings-value">₦{{ toast.data.erranderShare.toLocaleString() }}</span>
                <span class="inapp-earnings-meta">
                  {{ toast.data.itemCount || 0 }} item{{ (toast.data.itemCount || 0) !== 1 ? 's' : '' }}
                </span>
              </div>
            </div>

            <button
              type="button"
              class="inapp-close"
              aria-label="Dismiss notification"
              @click.stop="dismissToast(toast.id)"
            >
              <X :size="14" />
            </button>
          </div>

          <div
            v-if="toast.type === 'NEW_ORDER_AVAILABLE' && resolveOrderId(toast)"
            class="inapp-actions"
          >
            <button type="button" class="inapp-action is-secondary" @click="viewManifest(toast)">
              View Details
            </button>
            <button
              type="button"
              class="inapp-action is-primary"
              :disabled="toast.accepting"
              @click="acceptOrder(toast)"
            >
              {{ toast.accepting ? 'Accepting…' : 'Accept Order' }}
            </button>
          </div>

          <div
            v-else-if="toast.type === 'NEW_CHAT_MESSAGE' && resolveOrderId(toast)"
            class="inapp-actions"
          >
            <NuxtLink
              :to="`/deliveries/${resolveOrderId(toast)}?openChat=${toast.data?.senderId || 'true'}`"
              class="inapp-action is-secondary"
              @click="dismissToast(toast.id)"
            >
              Reply to Chat
            </NuxtLink>
          </div>

          <div v-else-if="resolveOrderId(toast)" class="inapp-actions">
            <NuxtLink
              :to="`/deliveries/${resolveOrderId(toast)}${toast.type === 'ORDER_CONFIRMED' ? '?receipt=1' : ''}`"
              class="inapp-action is-secondary"
              @click="dismissToast(toast.id)"
            >
              View Order
            </NuxtLink>
          </div>

          <div class="inapp-progress" aria-hidden="true"><i /></div>
        </div>
      </TransitionGroup>
    </Teleport>
  </ClientOnly>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { Bell, CheckCircle2, MessageSquare, Package, Truck, X } from 'lucide-vue-next'
import { GATEWAY_ENDPOINT_WITH_AUTH as api } from '@/api_factory/axios.config'
import { useCustomToast } from '@/composables/core/useCustomToast'

const { showToast } = useCustomToast()

const emit = defineEmits<{
  (e: 'accept', data: any): void
  (e: 'view', data: any): void
  (e: 'dismiss', id: string): void
}>()

interface InAppToast {
  id: string
  title: string
  body: string
  type: string
  data?: any
  accepting?: boolean
  timer?: ReturnType<typeof setTimeout>
  createdAt?: string
  duration?: number
}

const activeToasts = ref<InAppToast[]>([])
const dismissTimers = new Map<string, ReturnType<typeof setTimeout>>()

const toastIcon = (type: string) => {
  switch (type) {
    case 'NEW_ORDER_AVAILABLE': return Package
    case 'ORDER_ACCEPTED': return CheckCircle2
    case 'NEW_CHAT_MESSAGE': return MessageSquare
    case 'ORDER_STATUS_UPDATE': return Truck
    default: return Bell
  }
}

const toastTone = (type: string) => {
  switch (type) {
    case 'NEW_ORDER_AVAILABLE': return 'is-new'
    case 'ORDER_ACCEPTED': return 'is-success'
    case 'ORDER_STATUS_UPDATE': return 'is-info'
    case 'NEW_CHAT_MESSAGE': return 'is-chat'
    default: return 'is-neutral'
  }
}

const addToast = (toast: InAppToast) => {
  // Handle clear command
  if (toast.type === 'CLEAR_ORDER_TOASTS') {
    const orderId = toast.data?.orderId || toast.data?._id || toast.data?.orderNumber
    if (orderId) {
      const existing = activeToasts.value.filter(t => t.data?.orderId === orderId || t.data?._id === orderId || t.data?.orderNumber === orderId)
      existing.forEach(e => dismissToast(e.id))
    }
    return
  }

  // Clear existing toasts for the same order if this is an update or accepted bid
  if (toast.type === 'ORDER_BID_ACCEPTED' || toast.type === 'ORDER_STATUS_UPDATE' || toast.type === 'ORDER_ACCEPTED') {
    const orderId = toast.data?.orderId || toast.data?._id || toast.data?.orderNumber
    if (orderId) {
      const existing = activeToasts.value.filter(t => t.data?.orderId === orderId || t.data?._id === orderId || t.data?.orderNumber === orderId)
      existing.forEach(e => dismissToast(e.id))
    }
  }

  // Prevent duplicates
  if (activeToasts.value.some(t => t.id === toast.id)) return
  
  // Limit to 5 visible toasts
  if (activeToasts.value.length >= 5) {
    const oldest = activeToasts.value[activeToasts.value.length - 1]
    dismissToast(oldest.id)
  }
  
  toast.duration = toast.type === 'NEW_ORDER_AVAILABLE' ? 15000 : 8000
  activeToasts.value.unshift(toast)

  // Auto-dismiss after 15 seconds for new orders, 8 seconds for others
  const timer = setTimeout(() => dismissToast(toast.id), toast.duration)
  dismissTimers.set(toast.id, timer)
  
  // Play notification sound
  playNotificationSound(toast.type)
}

const dismissToast = (id: string) => {
  activeToasts.value = activeToasts.value.filter(t => t.id !== id)
  const timer = dismissTimers.get(id)
  if (timer) {
    clearTimeout(timer)
    dismissTimers.delete(id)
  }
  emit('dismiss', id)
}

const pauseDismiss = (id: string) => {
  const timer = dismissTimers.get(id)
  if (timer) {
    clearTimeout(timer)
    dismissTimers.delete(id)
  }
}

const resumeDismiss = (id: string) => {
  const toast = activeToasts.value.find(t => t.id === id)
  if (!toast) return
  const duration = toast.duration || (toast.type === 'NEW_ORDER_AVAILABLE' ? 15000 : 8000)
  const timer = setTimeout(() => dismissToast(id), duration)
  dismissTimers.set(id, timer)
}

const resolveOrderId = (toast: InAppToast): string | undefined => {
  const data = toast?.data
  const candidates = [
    data?.orderId,
    data?._id,
    data?.id,
    data?.order?._id,
    data?.order?.id,
    (toast as any)?.orderId,
  ]
  for (const c of candidates) {
    if (c === undefined || c === null) continue
    const s = String(c).trim()
    if (s && s !== 'undefined' && s !== 'null') return s
  }
  return undefined
}

const viewManifest = (toast: InAppToast) => {
  const orderId = resolveOrderId(toast)
  if (!orderId) {
    dismissToast(toast.id)
    navigateTo('/deliveries/pool')
    return
  }
  emit('view', toast.data)
  navigateTo(`/deliveries/pool?orderId=${orderId}`)
  dismissToast(toast.id)
}

const acceptOrder = async (toast: InAppToast) => {
  const orderId = resolveOrderId(toast)
  if (!orderId) {
    showToast({
      title: 'Order reference missing',
      message: 'Opening Available Errands so you can claim it directly.',
      toastType: 'error',
      duration: 4000,
    })
    dismissToast(toast.id)
    navigateTo('/deliveries/pool')
    return
  }
  toast.accepting = true
  try {
    const res = await api.put(`/orders/${orderId}/accept`)
    if (res && (res as any).type !== 'ERROR') {
      showToast({
        title: '🎉 Order Accepted!',
        message: `You've accepted order #${toast.data?.orderNumber || ''}. Head to the store for pickup!`,
        toastType: 'success',
        duration: 5000,
      })
      dismissToast(toast.id)
      emit('accept', toast.data)
      // Navigate to the order details
      navigateTo(`/deliveries/${orderId}`)
    } else {
      showToast({
        title: 'Could not accept',
        message: (res as any)?.data?.message || 'This order may have been accepted by another rider.',
        toastType: 'error',
        duration: 5000,
      })
    }
  } catch (e: any) {
    showToast({
      title: 'Error',
      message: e?.response?.data?.message || 'Failed to accept order. It may already be taken.',
      toastType: 'error',
      duration: 5000,
    })
  } finally {
    toast.accepting = false
  }
}

const playNotificationSound = (type?: string) => {
  try {
    const AudioContext = window.AudioContext || (window as any).webkitAudioContext
    if (!AudioContext) return
    const ctx = new AudioContext()
    
    // Attempt to resume audio context if it was suspended by browser autoplay policy
    if (ctx.state === 'suspended') {
      ctx.resume()
    }

    if (type === 'NEW_ORDER_AVAILABLE') {
      // Very loud aggressive siren
      for (let i = 0; i < 15; i++) {
        const oscillator = ctx.createOscillator()
        const gainNode = ctx.createGain()
        oscillator.connect(gainNode)
        gainNode.connect(ctx.destination)
        
        oscillator.type = 'square'
        // Alternate high and low pitch
        oscillator.frequency.setValueAtTime(i % 2 === 0 ? 1200 : 800, ctx.currentTime + (i * 0.2))
        
        // Very loud volume
        gainNode.gain.setValueAtTime(1.0, ctx.currentTime + (i * 0.2))
        gainNode.gain.setValueAtTime(0, ctx.currentTime + ((i + 1) * 0.2))
        
        oscillator.start(ctx.currentTime + (i * 0.2))
        oscillator.stop(ctx.currentTime + ((i + 1) * 0.2))
      }
    } else {
      const oscillator = ctx.createOscillator()
      const gainNode = ctx.createGain()
      oscillator.connect(gainNode)
      gainNode.connect(ctx.destination)
      oscillator.frequency.setValueAtTime(880, ctx.currentTime)
      oscillator.frequency.setValueAtTime(1100, ctx.currentTime + 0.1)
      gainNode.gain.setValueAtTime(0.1, ctx.currentTime)
      gainNode.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.3)
      oscillator.start(ctx.currentTime)
      oscillator.stop(ctx.currentTime + 0.3)
    }
  } catch (e) {
    console.error('Failed to play audio:', e)
  }
}

// Expose for parent component
defineExpose({ addToast, dismissToast, activeToasts })
</script>

<style scoped>
.inapp-toast-shelf {
  position: fixed;
  top: calc(env(safe-area-inset-top, 0px) + 0.75rem);
  left: 50%;
  z-index: 9999999;
  display: flex;
  flex-direction: column;
  gap: 0.7rem;
  width: min(calc(100vw - 1.5rem), 28rem);
  transform: translateX(-50%);
  pointer-events: none;
}

.inapp-toast {
  --toast-accent: #d8cfc5;
  --toast-accent-rgb: 216, 207, 197;
  position: relative;
  pointer-events: auto;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 1.15rem;
  background:
    radial-gradient(120% 160% at 100% 0%, rgba(255, 255, 255, 0.07), transparent 42%),
    linear-gradient(135deg, rgba(35, 27, 21, 0.98), rgba(17, 13, 10, 0.98));
  box-shadow:
    0 26px 70px -24px rgba(10, 7, 5, 0.62),
    0 8px 22px -10px rgba(10, 7, 5, 0.35);
  color: #fff;
  -webkit-backdrop-filter: blur(18px);
  backdrop-filter: blur(18px);
  transition: border-color 0.18s ease;
}

.inapp-toast:hover {
  border-color: rgba(255, 255, 255, 0.17);
}

.inapp-toast.is-new {
  --toast-accent: #ffad7d;
  --toast-accent-rgb: 255, 173, 125;
}

.inapp-toast.is-success {
  --toast-accent: #6ee7b7;
  --toast-accent-rgb: 110, 231, 183;
}

.inapp-toast.is-info {
  --toast-accent: #93c5fd;
  --toast-accent-rgb: 147, 197, 253;
}

.inapp-toast.is-chat {
  --toast-accent: #c4b5fd;
  --toast-accent-rgb: 196, 181, 253;
}

.inapp-halo {
  position: absolute;
  top: -4.75rem;
  right: -3.25rem;
  width: 11rem;
  height: 11rem;
  border-radius: 999px;
  background: radial-gradient(circle, rgba(var(--toast-accent-rgb), 0.28), transparent 68%);
  pointer-events: none;
}

.inapp-main {
  position: relative;
  display: flex;
  align-items: flex-start;
  gap: 0.8rem;
  padding: 0.95rem 0.95rem 0.85rem 1rem;
}

.inapp-icon {
  flex: none;
  display: grid;
  place-items: center;
  width: 2.25rem;
  height: 2.25rem;
  border: 1px solid rgba(var(--toast-accent-rgb), 0.22);
  border-radius: 0.85rem;
  background: rgba(var(--toast-accent-rgb), 0.13);
  color: var(--toast-accent);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08);
}

.inapp-icon :deep(svg),
.inapp-icon > svg {
  width: 1.15rem;
  height: 1.15rem;
  stroke-width: 2.2;
}

.inapp-copy {
  flex: 1;
  min-width: 0;
  padding-top: 0.05rem;
}

.inapp-title {
  margin: 0;
  color: #fffaf5;
  font-size: 0.84rem;
  font-weight: 750;
  line-height: 1.35;
  letter-spacing: -0.01em;
}

.inapp-body {
  margin: 0.2rem 0 0;
  color: rgba(255, 247, 239, 0.66);
  font-size: 0.78rem;
  font-weight: 500;
  line-height: 1.45;
  overflow-wrap: anywhere;
}

.inapp-earnings {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  margin-top: 0.55rem;
  padding: 0.3rem 0.55rem;
  border: 1px solid rgba(110, 231, 183, 0.22);
  border-radius: 0.55rem;
  background: rgba(110, 231, 183, 0.1);
}

.inapp-earnings-value {
  color: #6ee7b7;
  font-size: 0.78rem;
  font-weight: 800;
}

.inapp-earnings-meta {
  color: rgba(255, 247, 239, 0.55);
  font-size: 0.68rem;
  font-weight: 600;
}

.inapp-close {
  flex: none;
  display: grid;
  place-items: center;
  width: 1.75rem;
  height: 1.75rem;
  margin: -0.15rem -0.25rem 0 0;
  border: 0;
  border-radius: 0.6rem;
  background: transparent;
  color: rgba(255, 255, 255, 0.36);
  cursor: pointer;
  transition: background 0.15s ease, color 0.15s ease;
}

.inapp-close:hover {
  background: rgba(255, 255, 255, 0.08);
  color: #fff;
}

.inapp-actions {
  position: relative;
  display: flex;
  gap: 0.5rem;
  margin: 0 0.95rem 0.85rem;
  padding-top: 0.75rem;
  border-top: 1px solid rgba(255, 255, 255, 0.08);
}

.inapp-action {
  flex: 1;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 2.35rem;
  padding: 0.5rem 0.75rem;
  border-radius: 0.8rem;
  font-size: 0.76rem;
  font-weight: 750;
  line-height: 1.2;
  text-align: center;
  text-decoration: none;
  cursor: pointer;
  transition: background 0.15s ease, filter 0.15s ease, border-color 0.15s ease;
}

.inapp-action.is-secondary {
  color: #fff4e9;
  border: 1px solid rgba(255, 255, 255, 0.11);
  background: rgba(255, 255, 255, 0.06);
}

.inapp-action.is-secondary:hover {
  border-color: rgba(255, 255, 255, 0.18);
  background: rgba(255, 255, 255, 0.11);
}

.inapp-action.is-primary {
  color: #1a100a;
  border: 1px solid #ff7a3d;
  background: #ff7a3d;
  box-shadow: 0 10px 24px -12px rgba(255, 92, 26, 0.7);
}

.inapp-action.is-primary:hover {
  filter: brightness(1.06);
}

.inapp-action:disabled {
  opacity: 0.55;
  cursor: wait;
}

.inapp-progress {
  height: 2px;
  margin: 0 1rem 0.6rem;
  overflow: hidden;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.08);
}

.inapp-progress i {
  display: block;
  width: 100%;
  height: 100%;
  border-radius: inherit;
  background: linear-gradient(90deg, rgba(var(--toast-accent-rgb), 0.45), var(--toast-accent));
  transform-origin: left center;
  animation: inapp-toast-timer var(--toast-duration, 8000ms) linear forwards;
}

.inapp-toast:hover .inapp-progress i {
  animation-play-state: paused;
}

@keyframes inapp-toast-timer {
  from { transform: scaleX(1); }
  to { transform: scaleX(0); }
}

.toast-enter-active {
  transition: opacity 0.26s ease, transform 0.26s cubic-bezier(0.16, 1, 0.3, 1);
}

.toast-leave-active {
  transition: opacity 0.18s ease, transform 0.18s ease;
}

.toast-enter-from,
.toast-leave-to {
  opacity: 0;
  transform: translateY(-0.65rem) scale(0.97);
}

.toast-move {
  transition: transform 0.22s ease;
}

@media (min-width: 768px) {
  .inapp-toast-shelf {
    left: auto;
    right: 1rem;
    transform: none;
  }
}

@media (prefers-reduced-motion: reduce) {
  .toast-enter-active,
  .toast-leave-active,
  .toast-move {
    transition: none;
  }

  .inapp-progress i {
    animation: none;
  }
}
</style>
