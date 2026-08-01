<script setup lang="ts">
</script>

<template>
  <div class="icon">
    <slot />
  </div>
</template>

<style scoped>
.icon {
  height: 20px;
  width: 20px;
  background: var(--color-background-primary);
  border: var(--border-normal);
  border-radius: var(--border-radius-small);
  box-sizing: border-box;
  display: flex;
  justify-content: center;
  align-items: center;
}
</style>
