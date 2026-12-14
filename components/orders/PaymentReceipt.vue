<template>
  <Teleport to="body">
    <Transition name="receipt-pop">
      <div v-if="modelValue" class="receipt-overlay" role="dialog" aria-modal="true" aria-label="Payment receipt">
        <div class="receipt-card">
          <div class="receipt-topbar">
            <img src="@/assets/img/logo-light.png" alt="Erranders" />
            <button type="button" class="receipt-close" aria-label="Close receipt" @click="$emit('update:modelValue', false)">×</button>
          </div>

          <div class="receipt-hero">
            <p class="receipt-kicker">OFFICIAL PAYMENT RECEIPT</p>
            <h2>Payment confirmed.</h2>
            <span class="receipt-stamp">PAID</span>
          </div>

          <div class="receipt-amount">
            <small>Total paid by customer</small>
            <strong>₦{{ money(order?.total) }}</strong>
            <p>{{ order?.paymentMethod === 'wallet' ? 'Erranders Wallet' : 'Card payment' }} · secured by Paystack</p>
          </div>

          <div class="receipt-store-alert">
            <span>STORE PROOF</span>
            <p>This errand is funded. The item cost below is held in escrow and can be released for the purchase.</p>
          </div>

          <div class="receipt-grid">
            <div><small>Item cost funded</small><b>₦{{ money(itemCost) }}</b></div>
            <div><small>Runner fee</small><b>₦{{ money(order?.deliveryFee || order?.runnerFee) }}</b></div>
            <div><small>Service charge</small><b>₦{{ money(order?.serviceFee) }}</b></div>
            <div><small>Paid on</small><b>{{ paidDate }}</b></div>
          </div>

          <div class="receipt-details">
            <div><span>Order</span><b>{{ order?.orderNumber || '—' }}</b></div>
            <div><span>Payment reference</span><b>{{ order?.paymentReference || 'Direct payment' }}</b></div>
            <div><span>Customer</span><b>{{ customerName }}</b></div>
            <div><span>Errand</span><b>{{ description }}</b></div>
          </div>

          <div class="receipt-barcode" aria-hidden="true" />
          <p class="receipt-legal">This receipt confirms the customer paid Erranders for order {{ order?.orderNumber }}. Keep it available for the vendor. Erranders Company Limited.</p>

          <div class="receipt-actions no-print">
            <button type="button" class="receipt-primary" @click="printReceipt">Print / Save receipt</button>
            <button type="button" class="receipt-secondary" @click="$emit('update:modelValue', false)">Close</button>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{ modelValue: boolean; order: any }>()
defineEmits<{ 'update:modelValue': [value: boolean] }>()

const money = (value: any) => Number(value || 0).toLocaleString('en-NG')
const itemCost = computed(() => Number(props.order?.customDetails?.estimatedItemCost || 0) + Number(props.order?.customDetails?.itemCostBuffer || 0))
const customerName = computed(() => {
  const customer = props.order?.customer
  if (!customer) return 'Erranders customer'
  return `${customer.firstName || ''} ${customer.lastName || ''}`.trim() || customer.email || 'Erranders customer'
})
const description = computed(() => String(props.order?.customDetails?.description || 'Custom errand').split('\n').filter(Boolean)[0] || 'Custom errand')
const paidDate = computed(() => {
  const raw = props.order?.paidAt || props.order?.updatedAt
  if (!raw) return 'Confirmed'
  return new Date(raw).toLocaleString('en-NG', { day: '2-digit', month: 'short', year: 'numeric', hour: '2-digit', minute: '2-digit' })
})
const printReceipt = () => window.print()
</script>

<style scoped>
.receipt-overlay { position: fixed; inset: 0; z-index: 100000; display: flex; align-items: flex-start; justify-content: center; overflow-y: auto; background: rgba(14,10,7,.78); padding: 24px 14px; backdrop-filter: blur(5px); }
.receipt-card { width: 100%; max-width: 470px; margin: auto; border-radius: 20px; background: #fffdf8; color: #17110c; padding: 24px; box-shadow: 0 30px 80px rgba(0,0,0,.34); }
.receipt-topbar { display: flex; align-items: center; justify-content: space-between; padding-bottom: 15px; border-bottom: 1px dashed #d9cfc2; }
.receipt-topbar img { width: 135px; height: auto; }
.receipt-close { display: grid; place-items: center; width: 30px; height: 30px; border: 1px solid #ddd2c5; border-radius: 999px; background: #fff; color: #766a5f; font-size: 21px; line-height: 1; cursor: pointer; }
.receipt-hero { position: relative; padding: 27px 0 14px; }
.receipt-kicker { margin: 0 0 7px; color: #a94b21; font-size: 7px; font-weight: 900; letter-spacing: .18em; }
.receipt-hero h2 { margin: 0; font-size: 28px; font-weight: 900; line-height: 1; letter-spacing: -.05em; }
.receipt-stamp { position: absolute; right: 0; top: 24px; border: 2px solid #2b9b5b; border-radius: 6px; padding: 5px 8px; color: #2b9b5b; font-size: 10px; font-weight: 900; letter-spacing: .13em; transform: rotate(8deg); }
.receipt-amount { border-radius: 11px; background: #15100c; padding: 16px 17px; color: #fff; }
.receipt-amount small { display: block; color: #ac9f92; font-size: 8px; font-weight: 700; }
.receipt-amount strong { display: block; margin-top: 3px; color: #fff; font-size: 32px; font-weight: 900; letter-spacing: -.05em; }
.receipt-amount p { margin: 3px 0 0; color: #ab9e91; font-size: 8px; }
.receipt-store-alert { display: flex; gap: 9px; margin: 14px 0; border: 1px dashed #e1a27e; border-radius: 8px; background: #fff1e8; padding: 10px; }
.receipt-store-alert span { flex: none; border-radius: 4px; background: #f26a2e; padding: 3px 5px; color: #fff; font-size: 6px; font-weight: 900; letter-spacing: .08em; }
.receipt-store-alert p { margin: 0; color: #71351d; font-size: 8px; line-height: 1.4; }
.receipt-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 0; border: 1px solid #e4d9cc; border-radius: 8px; overflow: hidden; }
.receipt-grid div { padding: 10px; border-bottom: 1px solid #eee5da; }
.receipt-grid div:nth-child(odd) { border-right: 1px solid #eee5da; }
.receipt-grid div:nth-last-child(-n+2) { border-bottom: 0; }
.receipt-grid small { display: block; color: #8e8174; font-size: 7px; }
.receipt-grid b { display: block; margin-top: 3px; font-size: 10px; }
.receipt-details { display: grid; gap: 7px; margin-top: 14px; }
.receipt-details div { display: flex; justify-content: space-between; gap: 12px; font-size: 8px; }
.receipt-details span { color: #8e8174; }
.receipt-details b { max-width: 65%; text-align: right; font-size: 8px; overflow-wrap: anywhere; }
.receipt-barcode { height: 31px; margin: 17px 0 8px; opacity: .75; background: repeating-linear-gradient(90deg, #201913 0 1px, transparent 1px 3px, #201913 3px 5px, transparent 5px 8px); }
.receipt-legal { margin: 0; color: #9b8d80; font-size: 7px; line-height: 1.5; }
.receipt-actions { display: grid; grid-template-columns: 1fr auto; gap: 7px; margin-top: 17px; }
.receipt-primary, .receipt-secondary { border-radius: 7px; padding: 12px 12px; font: inherit; font-size: 9px; font-weight: 800; cursor: pointer; }
.receipt-primary { border: 0; background: #f26a2e; color: #fff; }
.receipt-primary:hover { background: #d8561f; }
.receipt-secondary { border: 1px solid #ded3c5; background: transparent; color: #776b60; }
.receipt-pop-enter-active, .receipt-pop-leave-active { transition: opacity .18s ease; }
.receipt-pop-enter-from, .receipt-pop-leave-to { opacity: 0; }
@media (max-width: 420px) { .receipt-card { padding: 18px; border-radius: 15px; } .receipt-hero h2 { font-size: 25px; } .receipt-amount strong { font-size: 29px; } }
@media print {
  :global(body *) { visibility: hidden !important; }
  .receipt-card, .receipt-card * { visibility: visible !important; }
  .receipt-overlay { position: static; display: block; padding: 0; background: #fff; }
  .receipt-card { position: absolute; inset: 0; max-width: none; border-radius: 0; box-shadow: none; }
  .no-print { display: none !important; }
}
</style>
