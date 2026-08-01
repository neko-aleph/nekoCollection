<script setup lang="ts">
const props = defineProps<{
  width: number;
  height: number;
  marginTop?: number;
}>();
</script>

<template>
  <div class="placeholder">
    <slot />
  </div>
</template>

<style scoped>
.placeholder {
  width: v-bind(props.width + "px");
  height: v-bind(props.height + "px");
  margin-top: v-bind(props.marginTop + "px");
  background: var(--color-background-secondary);
  border-radius: var(--border-radius-normal);
  border: var(--border-normal);
  box-sizing: border-box;
  background-image: linear-gradient(
    to right,
    var(--color-background-secondary) 0%,
    var(--color-wave) 20%,
    var(--color-background-secondary) 40%,
    var(--color-background-secondary) 100%
  );
  background-repeat: no-repeat;
  background-size: 200% 100%;
  animation: shimmer 0.75s infinite linear;
}

@keyframes shimmer {
  0% {
    background-position: 200% 0;
  }
  100% {
    background-position: -200% 0;
  }
}

@media (max-width: var(--max-width-mobile)) {
  .placeholder {
    max-width: min(calc(100vw - 40px), 400px);
  }
}
</style>
