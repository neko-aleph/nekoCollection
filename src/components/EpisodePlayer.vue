<script setup lang="ts">
import { computed } from "vue";
import { useRoute } from "vue-router";
import Placeholder from "./Placeholder.vue";
import { iFrameProviders } from "../constants/iFrameProviders.ts";

const props = defineProps<{
  episodeNumber: number;
  episodesFetched: boolean;
}>();

const route = useRoute();

const src = computed(() => {
  return `${iFrameProviders[route.params.source as string]}/${route.params.titleId}/${props.episodeNumber}/sub`
});
</script>

<template>
  <Placeholder :height="384" :width="682" class="player" :key="episodeNumber">
    <iframe
      v-if="episodeNumber && episodesFetched"
      :src="src"
      frameBorder="0"
      scrolling="no"
      allowFullScreen
    ></iframe>
  </Placeholder>
</template>

<style scoped>
.player {
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
}

iframe {
  height: 382px;
  width: 680px;
}

@media (max-width: var(--max-width-mobile)) {
  .player {
    width: min(calc(100vw - 40px), 400px);
    height: min(calc((100vw - 40px) / 9 * 16), 225px);
  }

  iframe {
    width: min(calc(100vw - 40px), 400px);
    height: min(calc((100vw - 40px) / 9 * 16), 225px);
  }
}
</style>
