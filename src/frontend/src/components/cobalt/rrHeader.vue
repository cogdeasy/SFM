<template>
  <header class="bg-white border-b border-rrgrey-400">
    <div class="flex items-center px-6 py-3">
      <router-link to="/" class="flex items-center">
        <img
          src="/rolls-royce-logo.png"
          alt="Rolls-Royce"
          class="h-12 w-auto"
        />
        <span class="ml-4 flex flex-col leading-tight">
          <span class="text-rrblue-800 text-xl font-semibold">
            Rolls-Royce {{ appTitleShort }}
          </span>
          <span class="text-rrgrey-700 text-sm">{{ appTitleLong }}</span>
        </span>
      </router-link>
      <nav class="ml-auto flex items-center space-x-8">
        <router-link
          v-for="(tab, index) in tabsText"
          :key="tab"
          :to="{ name: tabLinks[index] }"
          class="text-rrblue-800 text-base font-medium hover:underline"
          active-class="underline"
        >
          {{ tab }}
        </router-link>
      </nav>
    </div>
  </header>
</template>

<script lang="ts" setup>
import { PropType } from "vue";

defineProps({
  appTitleShort: { type: String as PropType<string>, default: "" },
  appTitleLong: { type: String as PropType<string>, default: "" },
  tabsText: { type: Array as PropType<string[]>, default: () => [] },
  tabLinks: { type: Array as PropType<string[]>, default: () => [] },
});
</script>
