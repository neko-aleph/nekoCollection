<script setup lang="ts"></script>

<template>
  <button class="base-button"><slot /></button>
</template>

<style scoped>
.base-button {
  font-family: var(--font-sans), sans-serif;
  font-size: 12px;
  height: 32px;
  background: var(--color-background-primary);
  color: var(--color-foreground-primary);
  border: var(--border-normal);
  border-radius: var(--border-radius-normal);
  box-sizing: border-box;
  transition: background 0.2s ease-in-out;
}

.base-button:hover {
  background: var(--color-background-secondary);
  cursor: pointer;
}

.base-button:active {
  background: var(--color-background-tertiary);
}

@media (max-width: var(--max-width-mobile)) {
  .base-button {
    font-size: 16px;
    height: 40px;
  }
}
</style>
