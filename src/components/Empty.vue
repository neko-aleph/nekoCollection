<script setup lang="ts">
const props = defineProps<{
  height: number;
}>();
</script>

<template>
  <span class="message">Nothing found</span>
</template>

<style scoped>
.message {
  width: 100%;
  height: v-bind(props.height + "px");
  text-align: center;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: var(--color-background-secondary);
  border: var(--border-normal);
  border-radius: var(--border-radius-normal);
  box-sizing: border-box;
}
</style>
