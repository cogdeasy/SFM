<template>
  <section class="bg-white">
    <div class="max-w-5xl mx-auto px-6 py-20">
      <h1 class="text-4xl text-rrblue-800 font-semibold">
        Rolls-Royce Software Factory Metrics
      </h1>
      <p class="mt-6 text-lg text-rrgrey-800 max-w-3xl">
        Delivery performance for the Software Factory, measured with the four
        key DORA metrics: deployment frequency, lead time for changes, time to
        restore service and change failure rate.
      </p>
      <div class="mt-10 flex gap-4">
        <router-link :to="{ name: 'DORA' }">
          <rrButton label="View DORA metrics" size="large" />
        </router-link>
        <router-link :to="{ name: 'About' }">
          <rrButton label="About this app" :primary="false" size="large" />
        </router-link>
      </div>
      <div class="mt-16 grid gap-6 md:grid-cols-4">
        <div
          v-for="metric in metrics"
          :key="metric.title"
          class="bg-rrgrey-100 border border-rrgrey-400 rounded-lg p-6"
        >
          <h2 class="text-rrblue-800 text-lg font-semibold">
            {{ metric.title }}
          </h2>
          <p class="mt-2 text-sm text-rrgrey-800">{{ metric.text }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script lang="ts" setup>
import { rrButton } from "../components/cobalt";

const metrics = [
  {
    title: "Deployment frequency",
    text: "How often the organisation successfully releases to production.",
  },
  {
    title: "Lead time for changes",
    text: "How long it takes a commit to get into production.",
  },
  {
    title: "Time to restore service",
    text: "How long it takes to recover from a failure in production.",
  },
  {
    title: "Change failure rate",
    text: "The percentage of deployments causing a failure in production.",
  },
];
</script>
