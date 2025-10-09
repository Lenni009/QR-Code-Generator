<script setup lang="ts">
import { useQRCode } from '@vueuse/integrations/useQRCode';
import { computed, reactive, ref, watchEffect } from 'vue';
import type { QRCodeToDataURLOptions } from 'qrcode';
import { refDebounced, syncRefs } from '@vueuse/core';

const inputText = ref('');
const backgroundColor = ref('#ffffff');
const foregroundColor = ref('#000000');
const isTransparent = ref(false);
const margin = ref(2);
const scale = ref(4);

const qrcode = ref('');
const qrcodeDebounced = refDebounced(qrcode, 10); // slightly debounced to avoid screen flashes when selecting colour

const calculatedBackgroundColor = computed(() => (isTransparent.value ? '#0000' : backgroundColor.value)); // #0000 is transparent, the fourth digit is the alpha

const options: QRCodeToDataURLOptions = reactive({
  color: {
    dark: foregroundColor,
    light: calculatedBackgroundColor,
  },
  margin,
  scale,
});

// this is kinda cursed, but it wouldn't work otherwise
watchEffect(() => syncRefs(useQRCode(inputText, options), qrcode));
</script>

<template>
  <header>
    <h1>QR-Code Generator</h1>
  </header>

  <main class="generator">
    <div class="input">
      <label>
        <span>Inhalt</span>
        <input
          v-model="inputText"
          type="text"
        />
      </label>

      <label>
        <span>Hintergrund</span>
        <input
          v-model="backgroundColor"
          type="color"
          :disabled="isTransparent"
        />
      </label>

      <label>
        <input
          v-model="isTransparent"
          type="checkbox"
        />
        <span>Hintergrund transparent</span>
      </label>

      <label>
        <span>Vordergrund</span>
        <input
          v-model="foregroundColor"
          type="color"
        />
      </label>

      <label>
        <span>Größe</span>
        <input
          v-model="scale"
          max="20"
          min="1"
          type="range"
        />
      </label>

      <label>
        <span>Margin</span>
        <input
          v-model="margin"
          max="10"
          min="0"
          type="range"
        />
      </label>
    </div>

    <div class="output">
      <template v-if="qrcodeDebounced">
        <a
          :href="qrcodeDebounced"
          role="button"
          download
          >Download</a
        >

        <!-- basically copied from the VueUse demo -->
        <img
          :src="qrcodeDebounced"
          alt="QR-Code"
          class="qr-code"
        />
      </template>
    </div>
  </main>

  <footer class="footer">
    <p><a href="imprint">Impressum</a> | <a href="privacy">Datenschutz</a></p>
  </footer>
</template>

<style scoped>
header {
  text-align: center;
  margin-block: 1rem;
}

.generator {
  display: flex;
  gap: 1rem;

  & > * {
    flex: 1;
  }
}

.qr-code {
  display: block;
  margin-block-start: 1rem;
  margin-block-end: 5rem;
}

.footer {
  text-align: center;
}
</style>
