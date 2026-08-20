<template>
  <button
    :class="[
      'uppercase tracking-wide rounded-full border transition-colors focus:outline-none',
      sizeClasses,
      primary
        ? 'bg-rrblue-800 text-white border-rrblue-800 hover:bg-rrblue-600'
        : 'bg-white text-rrblue-800 border-rrblue-800 hover:bg-rrgrey-200',
    ]"
    type="button"
  >
    <slot>{{ label }}</slot>
  </button>
</template>

<script lang="ts" setup>
import { computed, PropType } from "vue";

const props = defineProps({
  label: { type: String as PropType<string>, default: "" },
  primary: { type: Boolean as PropType<boolean>, default: true },
  size: { type: String as PropType<string>, default: "medium" },
});

const sizeClasses = computed(() => {
  if (props.size === "small") return "text-xs px-4 py-1";
  if (props.size === "large") return "text-base px-8 py-3";
  return "text-sm px-6 py-2";
});
</script>
