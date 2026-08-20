<template>
  <footer class="mt-auto bg-rrblue-800 text-white">
    <div class="px-6 py-8 flex flex-col md:flex-row md:items-start md:gap-12">
      <div class="flex items-center mb-4 md:mb-0">
        <img
          src="/rolls-royce-logo.png"
          alt="Rolls-Royce"
          class="h-12 w-auto bg-white rounded p-1"
        />
        <span class="ml-4 text-lg font-semibold">
          Rolls-Royce {{ appTitle }}
        </span>
      </div>
      <p class="text-sm max-w-3xl text-rrgrey-200">{{ appText }}</p>
    </div>
    <div class="px-6 py-3 text-xs border-t border-rrblue-600">
      &copy; {{ new Date().getFullYear() }} Rolls-Royce plc &mdash; Software
      Factory. Open source under the MIT licence.
    </div>
  </footer>
</template>

<script lang="ts" setup>
import { PropType } from "vue";

defineProps({
  appTitle: { type: String as PropType<string>, default: "" },
  appText: { type: String as PropType<string>, default: "" },
});
</script>
