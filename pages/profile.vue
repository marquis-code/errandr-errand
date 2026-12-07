<template>
 <div class="profile-page">
   <div class="page-header">
     <PageBack class="lg:hidden" />
     <div class="page-header-text">
       <h1 class="page-title">My profile</h1>
       <p class="page-sub">Your details and account settings.</p>
     </div>
   </div>

 <div v-if="loading" class="space-y-4">
 <div v-for="i in 3" :key="i" class="h-24 bg-white rounded-lg border border-gray-50 animate-pulse"></div>
 </div>

 <div v-else class="space-y-6">
 <!-- Avatar & Name -->
 <div class="bg-white rounded-lg border border-gray-50 p-3.5">
 <div class="flex items-center gap-3.5">
 <div class="w-14 h-14 rounded-full bg-[#FF5C1A] text-white flex items-center justify-center font-bold text-lg border border-gray-25 shadow-[#FF5C1A]/20 flex-shrink-0">
 {{ userInitials }}
 </div>
 <div class="flex-1 min-w-0">
 <h2 class="text-lg font-bold text-gray-900 tracking-tight">{{ userDisplayName }}</h2>
 <p class="text-[13px] text-gray-400 truncate">{{ user?.email }}</p>
 <div class="flex items-center gap-2 mt-1.5">
 <span v-if="errandrProfile?.isVerified" class="text-[10px] font-semibold text-emerald-600 bg-emerald-50 px-2.5 py-1 rounded-md border border-emerald-100">Verified Rider</span>
 <span v-if="errandrProfile?.rating >= 4.5" class="text-[10px] font-semibold text-amber-600 bg-amber-50 px-2.5 py-1 rounded-md border border-amber-100">⭐ Top Rated</span>
 <span v-if="isOnline" class="text-[10px] font-semibold text-emerald-600 bg-emerald-50 px-2.5 py-1 rounded-md border border-emerald-100">🟢 Online</span>
 <span v-else class="text-[10px] font-semibold text-gray-500 bg-gray-50 px-2.5 py-1 rounded-md border border-gray-50">Offline</span>
 </div>
 </div>
 </div>
 </div>

 <!-- Personal Information -->
 <div class="bg-white rounded-lg border border-gray-50 overflow-hidden">
 <div class="px-4 py-4 border-b border-gray-50 flex items-center justify-between">
 <h3 class="text-base font-bold text-gray-900">Personal Information</h3>
 <button v-if="!isEditing" @click="startEdit" class="text-sm font-semibold text-[#FF5C1A] hover:underline">Edit</button>
 <div v-else class="flex gap-2">
 <button @click="saveProfile" :disabled="saving" class="text-sm font-semibold text-white bg-[#FF5C1A] px-4 py-1.5 rounded-lg hover:brightness-110 transition-all disabled:opacity-50">
 {{ saving ? 'Saving...' : 'Save' }}
 </button>
 <button @click="cancelEdit" class="text-sm font-semibold text-gray-500 hover:text-gray-700">Cancel</button>
 </div>
 </div>

 <div class="p-4 space-y-5">
 <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
 <div>
 <label class="text-[11px] font-medium text-gray-400 tracking-wider mb-1.5 block">First Name</label>
 <input 
 v-model="form.firstName"
 :disabled="!isEditing"
 class="w-full px-4 py-2.5 bg-gray-50 border border-gray-50 rounded-xl text-base font-medium focus:ring-2 focus:ring-[#FF5C1A]/20 focus:bg-white focus:border-[#FF5C1A]/30 transition-all disabled:opacity-60 disabled:cursor-not-allowed"
 />
 </div>
 <div>
 <label class="text-[11px] font-medium text-gray-400 tracking-wider mb-1.5 block">Last Name</label>
 <input 
 v-model="form.lastName"
 :disabled="!isEditing"
 class="w-full px-4 py-2.5 bg-gray-50 border border-gray-50 rounded-xl text-base font-medium focus:ring-2 focus:ring-[#FF5C1A]/20 focus:bg-white focus:border-[#FF5C1A]/30 transition-all disabled:opacity-60 disabled:cursor-not-allowed"
 />
 </div>
 </div>
 <div>
 <label class="text-[11px] font-medium text-gray-400 tracking-wider mb-1.5 block">Email Address</label>
 <input 
 :value="user?.email"
 disabled
 class="w-full px-4 py-2.5 bg-gray-50 border border-gray-50 rounded-xl text-base font-medium opacity-60 cursor-not-allowed"
 />
 </div>
 <div>
 <label class="text-[11px] font-medium text-gray-400 tracking-wider mb-1.5 block">Phone Number</label>
 <input 
 v-model="form.phone"
 :disabled="!isEditing"
 class="w-full px-4 py-2.5 bg-gray-50 border border-gray-50 rounded-xl text-base font-medium focus:ring-2 focus:ring-[#FF5C1A]/20 focus:bg-white focus:border-[#FF5C1A]/30 transition-all disabled:opacity-60 disabled:cursor-not-allowed"
 placeholder="Enter your phone number"
 />
 </div>
 </div>
 </div>

 <!-- Account Stats -->
 <div class="bg-white rounded-lg border border-gray-50 overflow-hidden">
 <div class="px-4 py-4 border-b border-gray-50">
 <h3 class="text-base font-bold text-gray-900">Account Overview</h3>
 </div>
 <div class="p-4">
 <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
 <div class="text-center p-4 bg-gray-50 rounded-xl">
 <p class="text-2xl font-bold text-gray-900 mb-1">{{ errandrProfile?.totalDeliveries || 0 }}</p>
 <p class="text-[11px] text-gray-400 font-medium">Deliveries</p>
 </div>
 <div class="text-center p-4 bg-gray-50 rounded-xl">
 <p class="text-2xl font-bold text-gray-900 mb-1">{{ (errandrProfile?.rating || 0).toFixed(1) }}</p>
 <p class="text-[11px] text-gray-400 font-medium">Rating</p>
 </div>
 <div class="text-center p-4 bg-gray-50 rounded-xl">
 <p class="text-2xl font-bold text-gray-900 mb-1">{{ errandrProfile?.rank || '—' }}</p>
 <p class="text-[11px] text-gray-400 font-medium">Rank</p>
 </div>
 <div class="text-center p-4 bg-gray-50 rounded-xl">
 <p class="text-2xl font-bold text-gray-900 mb-1">{{ memberSince }}</p>
 <p class="text-[11px] text-gray-400 font-medium">Member Since</p>
 </div>
 </div>
 </div>
 </div>

 <!-- Campus - read only, fixed by the account -->
 <div v-if="campus" class="bg-white rounded-lg border border-gray-50 overflow-hidden">
 <div class="px-4 py-4 border-b border-gray-50">
 <h3 class="text-base font-bold text-gray-900">Campus</h3>
 </div>
 <div class="p-4">
 <div class="flex items-center gap-3">
 <div class="w-10 h-10 rounded-lg bg-gray-50 text-[#FF5C1A] flex items-center justify-center shrink-0">
 <MapPin class="w-5 h-5" />
 </div>
 <div class="min-w-0 flex-1">
 <div class="flex items-center gap-2 flex-wrap">
 <span v-if="campus.shortName" class="text-[10px] font-semibold text-[#FF5C1A] bg-[#FF5C1A]/10 px-2 py-0.5 rounded-md">{{ campus.shortName }}</span>
 <span class="text-sm font-bold text-gray-900 truncate">{{ campus.name }}</span>
 </div>
 <p v-if="campusLocation" class="text-sm text-gray-400 truncate mt-0.5">{{ campusLocation }}</p>
 </div>
 </div>
 <p class="text-sm text-gray-400 mt-3">You receive errands from this campus only. The campus is fixed by your account and cannot be changed here.</p>
 </div>
 </div>

 <!-- Availability Toggle -->
 <div class="bg-white rounded-lg border border-gray-50 overflow-hidden">
 <div class="px-4 py-4 border-b border-gray-50">
 <h3 class="text-base font-bold text-gray-900">Availability</h3>
 </div>
 <div class="p-4">
 <div class="flex items-center justify-between">
 <div>
 <p class="text-sm font-semibold text-gray-900">Accept New Deliveries</p>
 <p class="text-sm text-gray-400 mt-0.5">Toggle to go online or offline for new orders</p>
 </div>
 <button 
 @click="toggleAvailability" 
 :disabled="togglingStatus"
 :class="isOnline ? 'bg-emerald-500' : 'bg-gray-300'"
 class="relative inline-flex h-7 w-12 items-center rounded-full transition-colors disabled:opacity-50"
 >
 <span 
 :class="isOnline ? 'translate-x-6' : 'translate-x-1'"
 class="inline-block h-5 w-5 transform rounded-full bg-white border border-gray-25 transition-transform"
 />
 </button>
 </div>
 </div>
 </div>

 <!-- Cold chain: a rider opts in before pharmacy orders that need it can be accepted -->
 <div class="bg-white rounded-lg border border-gray-50 overflow-hidden">
 <div class="p-4">
 <div class="flex items-center justify-between gap-3">
 <div class="min-w-0">
 <p class="text-sm font-semibold text-gray-900">Cold bag</p>
 <p class="text-sm text-gray-400 mt-0.5">Accept medicine that must stay cold (2–8°C)</p>
 </div>
 <button
 @click="toggleColdChain"
 :disabled="togglingColdChain"
 :class="hasColdChainBag ? 'bg-[#FF5C1A]' : 'bg-gray-300'"
 class="relative inline-flex h-7 w-12 shrink-0 items-center rounded-full transition-colors disabled:opacity-50"
 >
 <span :class="hasColdChainBag ? 'translate-x-6' : 'translate-x-1'" class="inline-block h-5 w-5 transform rounded-full bg-white border border-gray-25 transition-transform" />
 </button>
 </div>
 <p class="mt-3 text-[11px] leading-relaxed text-gray-400">
 Pharmacy orders carrying cold-chain medicine stay hidden until this is on. Only switch it on if you actually carry an
 insulated bag.
 </p>
 </div>
 </div>

 <!-- Security -->
 <div class="bg-white rounded-lg border border-gray-50 overflow-hidden">
 <div class="px-4 py-4 border-b border-gray-50">
 <h3 class="text-base font-bold text-gray-900">Security</h3>
 </div>
 <div class="p-4 space-y-4">
 <button type="button" @click="openPassword" class="w-full flex items-center justify-between px-4 py-3.5 text-sm font-medium text-gray-700 bg-gray-50 hover:bg-gray-100 rounded-xl transition-all group">
 <span class="flex items-center gap-3">
 <span class="text-base">🔒</span>
 Change Password
 </span>
 <ChevronRight class="w-4 h-4 text-gray-400 group-hover:translate-x-0.5 transition-transform" />
 </button>
 </div>
 </div>
 </div>
 </div>

 <!-- Change password: current + new, settled against /auth/change-password -->
 <Teleport to="body">
   <div v-if="passwordOpen" class="pwd-overlay" @click.self="closePassword">
     <div class="pwd-card" role="dialog" aria-modal="true" aria-labelledby="pwd-title">
       <h3 id="pwd-title" class="keep-type">Change password</h3>
       <p class="pwd-sub">At least 8 characters, and different from your current one.</p>

       <label for="pwd-current">Current password</label>
       <input id="pwd-current" v-model="passwordForm.currentPassword" type="password" autocomplete="current-password" />

       <label for="pwd-new">New password</label>
       <input id="pwd-new" v-model="passwordForm.newPassword" type="password" autocomplete="new-password" />

       <label for="pwd-confirm">Confirm new password</label>
       <input id="pwd-confirm" v-model="passwordForm.confirmPassword" type="password" autocomplete="new-password" @keyup.enter="submitPassword" />

       <p v-if="passwordError" class="pwd-error">{{ passwordError }}</p>

       <div class="pwd-actions">
         <button type="button" :disabled="changingPassword" @click="closePassword">Cancel</button>
         <button type="button" :disabled="changingPassword" @click="submitPassword">
           {{ changingPassword ? 'Updating…' : 'Update password' }}
         </button>
       </div>
     </div>
   </div>
 </Teleport>
</template>

<script setup lang="ts">
import PageBack from '@/components/ui/PageBack.vue'
import { ref, computed, onMounted, reactive } from 'vue'
import { ChevronRight, MapPin } from 'lucide-vue-next'
import { useUser } from '@/composables/modules/auth/user'
import { erranders_api } from '@/api_factory/modules/erranders'
import { institutions_api, institutionRefFrom, type Institution } from '@/api_factory/modules/institutions'
import { GATEWAY_ENDPOINT_WITH_AUTH as api } from '@/api_factory/axios.config'
import { auth_api } from '@/api_factory/modules/auth'
import { useCustomToast } from '@/composables/core/useCustomToast'

definePageMeta({
 layout: 'errander'
})

const { user } = useUser()
const { showToast } = useCustomToast()
const loading = ref(true)
const isEditing = ref(false)
const saving = ref(false)
const togglingStatus = ref(false)
const errandrProfile = ref<any>(null)

// The campus the rider is pinned to. Read-only: a rider cannot switch campus,
// so there is deliberately no picker here — only a confirmation of the account.
const campus = ref<Institution | null>(null)

const campusLocation = computed(() => {
 if (!campus.value) return ''
 return [campus.value.city, campus.value.state].filter(Boolean).join(', ')
 || campus.value.country
 || ''
})

const loadCampus = async () => {
 const populated = (user.value as any)?.institution

 // The signed-in payload sometimes already carries the whole campus document.
 if (populated && typeof populated === 'object' && populated.name) {
 campus.value = populated as Institution
 return
 }

 const ref_ = institutionRefFrom(populated)
 // No campus on the account - render nothing and send no header.
 if (!ref_) return

 try {
 const res: any = await institutions_api.get(ref_)
 const data = res?.data?.data || res?.data
 if (data && data.name) campus.value = data as Institution
 } catch (e) {
 // A campus that cannot be loaded simply hides the row; dispatch keeps working.
 }
}

const form = reactive({
 firstName: '',
 lastName: '',
 phone: '',
})

const userDisplayName = computed(() => {
 if (!user.value) return 'Rider'
 return `${user.value.firstName || ''} ${user.value.lastName || ''}`.trim() || user.value.email || 'Rider'
})

const userInitials = computed(() => {
 if (!user.value) return 'R'
 const first = user.value.firstName || ''
 const last = user.value.lastName || ''
 return ((first[0] || '') + (last[0] || '')).toUpperCase() || user.value.email?.[0]?.toUpperCase() || 'R'
})

const isOnline = computed(() => {
 return errandrProfile.value?.status === 'available' || errandrProfile.value?.status === 'AVAILABLE'
})

const memberSince = computed(() => {
 const date = errandrProfile.value?.createdAt || (user.value as any)?.createdAt
 if (!date) return '—'
 const d = new Date(date)
 return d.toLocaleDateString('en-US', { month: 'short', year: 'numeric' })
})

const loadProfile = async () => {
 loading.value = true
 try {
 const res = await erranders_api.getProfile()
 if (res && (res as any).type !== 'ERROR' && res.data) {
 errandrProfile.value = res.data
 hasColdChainBag.value = Boolean((res.data as any).hasColdChainBag)
 }
 
 // Pre-fill form
 form.firstName = user.value?.firstName || ''
 form.lastName = user.value?.lastName || ''
 form.phone = (errandrProfile.value as any)?.phone || (user.value as any)?.phone || ''
 } catch (e) {
 console.error('Failed to load profile:', e)
 // Still fill form with user data
 form.firstName = user.value?.firstName || ''
 form.lastName = user.value?.lastName || ''
 form.phone = ''
 } finally {
 loading.value = false
 }
}

const startEdit = () => {
 isEditing.value = true
}

const saveProfile = async () => {
 saving.value = true
 try {
 await api.put('/users/me', {
 firstName: form.firstName,
 lastName: form.lastName,
 phone: form.phone,
 })
 isEditing.value = false
 } catch (e) {
 console.error('Failed to update profile:', e)
 } finally {
 saving.value = false
 }
}

const cancelEdit = () => {
 form.firstName = user.value?.firstName || ''
 form.lastName = user.value?.lastName || ''
 form.phone = (errandrProfile.value as any)?.phone || (user.value as any)?.phone || ''
 isEditing.value = false
}

const hasColdChainBag = ref(false)
const togglingColdChain = ref(false)

const toggleColdChain = async () => {
  if (togglingColdChain.value) return
  togglingColdChain.value = true
  try {
    const next = !hasColdChainBag.value
    await erranders_api.setColdChain(next)
    hasColdChainBag.value = next
  } catch (e) {
    console.error('Could not update cold bag setting:', e)
  } finally {
    togglingColdChain.value = false
  }
}

const toggleAvailability = async () => {
 togglingStatus.value = true
 try {
 await erranders_api.toggleOnline()
 // Refresh profile to get updated status
 const res = await erranders_api.getProfile()
 errandrProfile.value = res.data
 } catch (e) {
 console.error('Failed to toggle status:', e)
 } finally {
 togglingStatus.value = false
 }
}

// ── Change password ────────────────────────────────────────────────
const passwordOpen = ref(false)
const changingPassword = ref(false)
const passwordError = ref('')
const passwordForm = reactive({ currentPassword: '', newPassword: '', confirmPassword: '' })

const openPassword = () => {
  passwordForm.currentPassword = ''
  passwordForm.newPassword = ''
  passwordForm.confirmPassword = ''
  passwordError.value = ''
  passwordOpen.value = true
}

const closePassword = () => {
  if (!changingPassword.value) passwordOpen.value = false
}

const submitPassword = async () => {
  if (changingPassword.value) return
  const { currentPassword, newPassword, confirmPassword } = passwordForm

  if (!currentPassword) {
    passwordError.value = 'Enter your current password.'
    return
  }
  if (newPassword.length < 8) {
    passwordError.value = 'The new password must be at least 8 characters.'
    return
  }
  if (newPassword !== confirmPassword) {
    passwordError.value = 'The two new passwords do not match.'
    return
  }

  changingPassword.value = true
  passwordError.value = ''
  try {
    await auth_api.changePassword({ currentPassword, newPassword })
    passwordOpen.value = false
    showToast({ title: 'Password updated', message: 'Your new password is in use.', toastType: 'success' })
  } catch (e: any) {
    const message = e?.response?.data?.message
    passwordError.value = Array.isArray(message)
      ? message[0]
      : message || 'Could not change your password. Try again.'
  } finally {
    changingPassword.value = false
  }
}

onMounted(loadProfile)
onMounted(loadCampus)

useHead({ title: 'Profile - Errandr' })
</script>

<style scoped>
.animate-fade-in {
 animation: fadeIn 0.5s ease-out;
}
@keyframes fadeIn {
 from { opacity: 0; transform: translateY(12px); }
 to { opacity: 1; transform: translateY(0); }
}

.profile-page {
  display: flex;
  flex-direction: column;
  gap: 10px;
  max-width: 1100px;
  margin: 0 auto;
  padding-bottom: 28px;
}

/*
 * The bottom tabs are fixed; on a phone the last card (Security) sat behind them and could
 * not be scrolled clear, especially with Safari's own toolbar showing. Reserve both.
 */
@media (max-width: 1023px) {
  .profile-page {
    padding-bottom: calc(112px + env(safe-area-inset-bottom));
  }
}

/* Change password sheet */
.pwd-overlay {
  position: fixed;
  inset: 0;
  z-index: 80;
  display: flex;
  align-items: flex-end;
  justify-content: center;
  padding: 14px;
  background: rgba(15, 23, 42, 0.45);
  backdrop-filter: blur(2px);
}

.pwd-card {
  width: 100%;
  max-width: 420px;
  background: #fff;
  border-radius: 20px;
  padding: 20px;
  box-shadow: 0 24px 60px rgba(15, 23, 42, 0.28);
}

@media (min-width: 640px) {
  .pwd-overlay { align-items: center; }
}

.pwd-card h3 {
  font-size: 18px;
  font-weight: 800;
  color: #14110d;
  letter-spacing: -0.02em;
}

.pwd-sub {
  margin-top: 2px;
  font-size: 13px;
  color: #9aa1ac;
}

.pwd-card label {
  display: block;
  margin: 14px 0 6px;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: #9aa1ac;
}

.pwd-card input {
  width: 100%;
  padding: 11px 14px;
  border-radius: 12px;
  border: 1px solid #eef0f3;
  background: #f8f9fb;
  font-size: 15px;
  color: #14110d;
}

.pwd-card input:focus {
  outline: none;
  border-color: rgba(255, 92, 26, 0.45);
  background: #fff;
  box-shadow: 0 0 0 3px rgba(255, 92, 26, 0.1);
}

.pwd-error {
  margin-top: 10px;
  font-size: 12.5px;
  font-weight: 600;
  color: #dc2626;
}

.pwd-actions {
  display: flex;
  gap: 10px;
  margin-top: 18px;
}

.pwd-actions button {
  flex: 1;
  padding: 12px;
  border-radius: 12px;
  font-size: 14px;
  font-weight: 700;
}

.pwd-actions button:first-child {
  background: #f4f5f7;
  color: #4b5563;
}

.pwd-actions button:last-child {
  background: #ff5c1a;
  color: #fff;
}

.pwd-actions button:disabled {
  opacity: 0.6;
}
</style>
