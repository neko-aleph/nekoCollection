<script setup lang="ts">
import ProxiedImage from "./ProxiedImage.vue";

defineProps<{
  image: string;
  size: string;
}>();
</script>

<template>
  <ProxiedImage :src="image" :class="[`cover`, size]" />
</template>

<style scoped>
.cover {
  width: 180px;
  height: 270px;
  background: var(--color-background-secondary);
  border: var(--border-normal);
  border-radius: var(--border-radius-normal);
  box-sizing: border-box;
  object-fit: cover;
}

.small {
  width: 100px;
  height: 150px;
}

.large {
  width: 180px;
  height: 270px;
}
</style>
