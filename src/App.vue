<script setup lang="ts">
import { computed, reactive, ref, watchEffect } from 'vue';
import { refDebounced, syncRefs } from '@vueuse/core';
import type { QRCodeToDataURLOptions } from 'qrcode';
import { useQRCode } from '@vueuse/integrations/useQRCode';

const inputText = ref('');
const backgroundColor = ref('#ffffff');
const foregroundColor = ref('#000000');
const isTransparent = ref(false);
const margin = ref(2);
const scale = ref(4); // oxlint-disable-line no-magic-numbers
const dimensions = reactive({
  width: 0,
  height: 0,
});

const qrcode = ref('');
const debounceTime = 10; // slightly debounced to avoid screen flashes when selecting colour
const qrcodeDebounced = refDebounced(qrcode, debounceTime);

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
watchEffect(() => syncRefs(useQRCode(inputText.value, options), qrcode));

async function updateDimensions(e: Event) {
  const img = e.target;
  if (!(img instanceof HTMLImageElement)) return;

  const imageBitmap = await createImageBitmap(img);
  const { width, height } = imageBitmap;

  dimensions.width = width;
  dimensions.height = height;

  imageBitmap.close();
}
</script>

<template>
  <header>
    <h1>QR-Code Generator</h1>
  </header>

  <main class="generator">
    <div class="input">
      <article>
        <details
          name="qrcode"
          open
        >
          <summary
            class="contrast outline"
            role="button"
          >
            Inhalt
          </summary>
          <label>
            <span>URL</span>
            <input
              v-model="inputText"
              type="text"
            />
          </label>
        </details>

        <details name="qrcode">
          <summary
            class="contrast outline"
            role="button"
          >
            Farben
          </summary>
          <label for="background"> Hintergrund</label>

          <label>
            <input
              v-model="isTransparent"
              role="switch"
              type="checkbox"
            />
            <span>Hintergrund transparent</span>
          </label>

          <!-- this div is necessary, otherwise the input would overflow -->
          <div>
            <input
              v-model="backgroundColor"
              :disabled="isTransparent"
              id="background"
              type="color"
            />
          </div>

          <label>
            <span>Vordergrund</span>
            <input
              v-model="foregroundColor"
              type="color"
            />
          </label>
        </details>

        <details name="qrcode">
          <summary
            class="contrast outline"
            role="button"
          >
            Design
          </summary>
          <label>
            <span>Größe</span>
            <input
              v-model="scale"
              max="30"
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
        </details>
      </article>
    </div>

    <div class="output">
      <article>
        <template v-if="qrcodeDebounced">
          <a
            :href="qrcodeDebounced"
            class="download-btn"
            role="button"
            download
            >Download</a
          >

          <!-- basically copied from the VueUse demo -->
          <img
            :src="qrcodeDebounced"
            alt="QR-Code"
            class="qr-code"
            @load="updateDimensions"
          />
          <p class="dimensions">{{ dimensions.width }} x {{ dimensions.height }}</p>
        </template>
      </article>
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

details {
  text-align: left;

  & > *:not(summary) {
    margin-inline-start: 1rem;
  }
}

.generator {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;

  & > * {
    flex: 1;
    min-width: 200px;
  }
}

.qr-code {
  display: block;
  margin-block: 1rem;
  margin-inline: auto;
  image-rendering: crisp-edges;
  border: 1px solid black;
}

.download-btn {
  display: block;
}

.dimensions {
  text-align: center;
}

.footer {
  text-align: center;
  margin-block-end: 5rem;
}

.border {
  border: 1px solid black;
}
</style>
