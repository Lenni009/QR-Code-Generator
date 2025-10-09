<script setup lang="ts">
import { useQRCode } from '@vueuse/integrations/useQRCode';
import { computed, reactive, ref, watchEffect } from 'vue';
import type { QRCodeToDataURLOptions } from 'qrcode';
import { refDebounced, syncRefs } from '@vueuse/core';

const inputText = ref('');
const backgroundColor = ref('#ffffff');
const foregroundColor = ref('#000000');
const isTransparent = ref(false);
const margin = ref(0);

const qrcode = ref('');
const qrcodeDebounced = refDebounced(qrcode, 10); // slightly debounced to avoid screen flashes when selecting colour

const calculatedBackgroundColor = computed(() => (isTransparent.value ? '#0000' : backgroundColor.value)); // #0000 is transparent, the fourth digit is the alpha

const options: QRCodeToDataURLOptions = reactive({
  color: {
    dark: foregroundColor,
    light: calculatedBackgroundColor,
  },
});

// this is kinda cursed, but it wouldn't work otherwise
watchEffect(() => syncRefs(useQRCode(inputText, options), qrcode));
</script>

<template>
  <input
    v-model="inputText"
    type="text"
  />
  <label>
    <input
      v-model="isTransparent"
      type="checkbox"
    />
    <span>Transparent</span>
  </label>

  <label>
    <input
      v-model="backgroundColor"
      type="color"
    />
    <span>Background</span>
  </label>

  <label>
    <input
      v-model="foregroundColor"
      type="color"
    />
    <span>Dots</span>
  </label>

  <label>
    <input
      v-model="margin"
      max="11"
      min="0"
      type="range"
    />
    <span>Margin</span>
  </label>

  <!-- basically copied from the VueUse demo -->
  <img
    v-if="qrcodeDebounced"
    :src="qrcodeDebounced"
    alt="QR-Code"
    style="background-color: black"
  />

  <a
    :href="qrcodeDebounced"
    download
    >Download</a
  >
</template>
