<template>
  <section class="pickup-card">
    <header class="pickup-head">
      <div class="min-w-0">
        <p class="pickup-eyebrow">Pickup list</p>
        <h3 class="pickup-title">
          {{ stores.length }} stores · collect in this order
        </h3>
      </div>
      <span class="pickup-badge">{{ readyCount }}/{{ stores.length }} ready</span>
    </header>

    <p class="pickup-hint">
      One delivery. Collect from each counter below, then drop everything at the address on the order.
    </p>

    <ol class="pickup-list">
      <li
        v-for="(store, index) in stores"
        :key="store.vendorId || index"
        class="pickup-stop"
        :class="{ done: store.collected }"
      >
        <div class="stop-rail">
          <span class="stop-number">{{ store.sequence || index + 1 }}</span>
          <span v-if="index < stores.length - 1" class="stop-line" aria-hidden="true" />
        </div>

        <div class="stop-body">
          <div class="stop-top">
            <div class="min-w-0">
              <p class="stop-name">{{ store.storeName || 'Store' }}</p>
              <p v-if="store.address" class="stop-address">
                <MapPin class="h-3 w-3 shrink-0" aria-hidden="true" />
                {{ store.address }}
              </p>
            </div>
            <span v-if="store.collected" class="stop-collected">Collected</span>
            <span v-else-if="store.ready" class="stop-ready">Ready</span>
            <span v-else-if="store.status === 'preparing'" class="stop-preparing">Preparing</span>
            <span v-else class="stop-waiting">Not started</span>
          </div>

          <div class="stop-actions">
            <button
              v-if="canCollect && store.ready && !store.collected"
              type="button"
              class="stop-action collect"
              @click="$emit('collect', store)"
            >
              <Check class="h-3 w-3" aria-hidden="true" />
              Mark collected
            </button>
            <a v-if="store.phone" :href="`tel:${store.phone}`" class="stop-action primary">
              <Phone class="h-3 w-3" aria-hidden="true" />
              Call store
            </a>
            <a
              v-if="store.location?.coordinates?.length === 2 && (store.location.coordinates[0] || store.location.coordinates[1])"
              :href="mapsLink(store.location.coordinates)"
              target="_blank"
              rel="noopener noreferrer"
              class="stop-action"
            >
              <Navigation class="h-3 w-3" aria-hidden="true" />
              Directions
            </a>
          </div>

          <div v-if="store.items?.length" class="stop-items">
            <p v-for="(item, itemIndex) in store.items" :key="itemIndex" class="stop-item">
              <span class="stop-item-qty">{{ item.quantity }}×</span>
              <span class="truncate">{{ item.name }}</span>
            </p>
          </div>
          <p v-else class="stop-empty">No items listed for this store.</p>

          <p v-if="store.note" class="stop-note">
            <MessageSquare class="h-3 w-3 shrink-0" aria-hidden="true" />
            {{ store.note }}
          </p>
        </div>
      </li>
    </ol>
  </section>
</template>

<script setup lang="ts">
import { computed } from 'vue';
import { Check, MapPin, MessageSquare, Navigation, Phone } from 'lucide-vue-next';

/**
 * The rider's stop-by-stop pickup list for a multi-store order.
 *
 * Deliberately read-only: the order status still drives the delivery, while this answers the
 * only question the rider has at the counter — which shop, what to collect, and who to call.
 */
const props = defineProps<{
  canCollect?: boolean;
  stores: Array<{
    vendorId?: string;
    sequence?: number;
    storeName?: string;
    address?: string;
    phone?: string;
    location?: { coordinates?: number[] } | null;
    note?: string;
    status?: string;
    ready?: boolean;
    collected?: boolean;
    items?: Array<{ name?: string; quantity?: number }>;
  }>;
}>();

defineEmits<{ collect: [store: any] }>();

const readyCount = computed(
  () => props.stores.filter((store) => store.collected || store.ready).length,
);

const mapsLink = (coordinates: number[]) => {
  const [lng, lat] = coordinates;
  return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`;
};
</script>

<style scoped>
.pickup-card {
  border: 1px solid #f1f5f9;
  border-radius: 16px;
  background: #fff;
  padding: 16px;
}
.pickup-head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 12px;
}
.pickup-eyebrow {
  margin: 0;
  font-size: 10px;
  font-weight: 800;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: #f97316;
}
.pickup-title {
  margin: 2px 0 0;
  font-size: 15px;
  font-weight: 800;
  color: #0f172a;
  letter-spacing: -0.01em;
}
.pickup-badge {
  flex-shrink: 0;
  border-radius: 999px;
  background: #fff7ed;
  color: #c2410c;
  font-size: 10px;
  font-weight: 800;
  padding: 5px 9px;
}
.pickup-hint {
  margin: 8px 0 14px;
  font-size: 11.5px;
  line-height: 1.45;
  color: #64748b;
}
.pickup-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 14px;
}
.pickup-stop {
  display: flex;
  gap: 10px;
}
.stop-rail {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 24px;
  flex-shrink: 0;
}
.stop-number {
  display: grid;
  place-items: center;
  width: 22px;
  height: 22px;
  border-radius: 7px;
  background: #0f172a;
  color: #fff;
  font-size: 11px;
  font-weight: 800;
}
.done .stop-number {
  background: #059669;
}
.stop-line {
  flex: 1;
  width: 2px;
  margin-top: 4px;
  border-left: 2px dashed #e2e8f0;
}
.stop-body {
  flex: 1;
  min-width: 0;
  padding-bottom: 2px;
}
.stop-top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 8px;
}
.stop-name {
  margin: 0;
  font-size: 13px;
  font-weight: 800;
  color: #0f172a;
}
.stop-address {
  display: flex;
  align-items: flex-start;
  gap: 4px;
  margin: 3px 0 0;
  font-size: 11.5px;
  line-height: 1.35;
  color: #64748b;
}
.stop-collected {
  flex-shrink: 0;
  font-size: 9.5px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: #047857;
  background: #ecfdf5;
  border-radius: 6px;
  padding: 3px 6px;
}
.stop-ready {
  flex-shrink: 0;
  font-size: 9.5px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: #c2410c;
  background: #fff7ed;
  border-radius: 6px;
  padding: 3px 6px;
}
.stop-preparing {
  flex-shrink: 0;
  font-size: 9.5px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: #a16207;
  background: #fefce8;
  border-radius: 6px;
  padding: 3px 6px;
}
.stop-waiting {
  flex-shrink: 0;
  font-size: 9.5px;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: #64748b;
  background: #f8fafc;
  border-radius: 6px;
  padding: 3px 6px;
}
.stop-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-top: 8px;
}
.stop-action {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 5px 8px;
  font-size: 10.5px;
  font-weight: 700;
  color: #334155;
  text-decoration: none;
}
.stop-action.primary {
  border-color: transparent;
  background: #ff5c1a;
  color: #fff;
}
.stop-action.collect {
  border-color: transparent;
  background: #059669;
  color: #fff;
}
.stop-items {
  margin-top: 9px;
  display: flex;
  flex-direction: column;
  gap: 3px;
  border-top: 1px solid #f1f5f9;
  padding-top: 8px;
}
.stop-item {
  display: flex;
  align-items: baseline;
  gap: 6px;
  margin: 0;
  font-size: 11.5px;
  color: #334155;
}
.stop-item-qty {
  flex-shrink: 0;
  font-weight: 800;
  color: #0f172a;
}
.stop-empty {
  margin: 9px 0 0;
  font-size: 11px;
  color: #94a3b8;
}
.stop-note {
  display: flex;
  align-items: flex-start;
  gap: 4px;
  margin: 8px 0 0;
  border-radius: 8px;
  background: #fffbeb;
  padding: 6px 8px;
  font-size: 11px;
  line-height: 1.35;
  color: #92400e;
}
</style>
