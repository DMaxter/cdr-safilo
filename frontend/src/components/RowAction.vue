<template>
  <button
    v-tooltip="label"
    type="button"
    class="inline-flex cursor-pointer items-center justify-center rounded-full text-gray-600 transition-colors hover:bg-gray-100 hover:text-pink-600 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-pink-500 min-h-11 min-w-11 sm:min-h-8 sm:min-w-8"
    :aria-label="label"
    @click="emit('click', $event)"
  >
    <Icon :icon="icon" />
  </button>
</template>

<script setup lang="ts">
defineProps<{
  icon: string;
  label: string;
}>();

const emit = defineEmits<{
  (e: "click", event: MouseEvent): void;
}>();
</script>
