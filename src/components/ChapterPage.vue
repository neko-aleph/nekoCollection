<script setup lang="ts">
import ProxiedImage from "./ProxiedImage.vue";

defineProps<{
  image: string;
  referer?: string;
}>();
</script>

<template>
  <ProxiedImage
    :src="image"
    :referer="referer"
    loading="lazy"
    class="page"
  />
</template>

<style scoped>
.page {
  width: 100%;
  object-fit: contain;
  content-visibility: auto;
  background: var(--color-background-secondary);
}
</style>
