<template>
  <div class="pos-integration">
    <h2>POS Integration Settings</h2>
    <div class="status-card">
      <span class="provider">{{ provider }}</span>
      <span :class="['status', syncStatus]">{{ syncStatus }}</span>
      <span class="last-sync">Last sync: {{ lastSyncAt }}</span>
    </div>
    <button @click="triggerSync" :disabled="syncing">
      {{ syncing ? 'Syncing...' : 'Sync Menu Now' }}
    </button>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const provider = ref('ToastTab Pro');
const syncStatus = ref('connected');
const lastSyncAt = ref('2026-03-25 09:00 AM');
const syncing = ref(false);

const triggerSync = async () => {
  syncing.value = true;
  syncing.value = false;
};
</script>
