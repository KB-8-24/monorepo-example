<template>
  <button class="btn" :class="[type, size]" @click="$emit('click')" :disabled="disabled">
    <slot />
  </button>
</template>

<script setup lang="ts">
defineProps<{
  type?: "primary" | "secondary" | "danger";
  size?: "sm" | "md" | "lg";
  disabled?: boolean;
}>();

defineEmits<{
  (e: "click"): void;
}>();
</script>

<style scoped>
.btn {
  padding: 8px 16px;
  border-radius: 4px;
  border: none;
  cursor: pointer;
  font-size: 14px;
}

.btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.primary {
  background-color: #0ee515;
  color: white;
}

.secondary {
  background-color: #e0e0e0;
  color: #333;
}

.danger {
  background-color: #ff4444;
  color: white;
}

.sm {
  padding: 4px 8px;
  font-size: 12px;
}

.lg {
  padding: 12px 24px;
  font-size: 16px;
}
</style>
