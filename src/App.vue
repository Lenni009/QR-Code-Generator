<script setup lang="ts">
import { useQRCode } from '@vueuse/integrations/useQRCode';
import { computed, reactive, ref } from 'vue';
import type { QRCodeToDataURLOptions } from 'qrcode';

const inputText = ref('');
const backgroundColor = ref('#ffffff');
const foregroundColor = ref('#000000');
const isTransparent = ref(false);
const margin = ref(0);

const calculatedBackgroundColor = computed(() => (isTransparent.value ? '#0000' : backgroundColor.value)); // #0000 is transparent, the fourth digit is the alpha

const options: QRCodeToDataURLOptions = reactive({
  color: {
    dark: foregroundColor,
    light: calculatedBackgroundColor,
  },
});

const qrcode = useQRCode(inputText, options);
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
    v-if="inputText"
    :src="qrcode"
    alt="QR-Code"
    style="background-color: black"
  />

  <a
    :href="qrcode"
    download
    >Download</a
  >
</template>
