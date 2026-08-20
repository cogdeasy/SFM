<template>
  <!-- Static sidebar for desktop -->
  <div class="hidden md:flex md:flex-shrink-0">
    <div class="flex flex-col w-64">
      <!-- Sidebar component, swap this element with another sidebar if you like -->
      <div class="flex-1 flex flex-col min-h-0 shadow-md">
        <div class="flex-1 flex flex-col pb-4 overflow-y-auto">
          <h1
            class="
              mx-auto
              text-center
              mt-5
              text-2xl
              font-semibold
              text-rrblue-800
            "
          >
            DORA<br />metrics
          </h1>
          <a
            href="https://www.devops-research.com/research.html"
            target="_blank"
            rel="noopener"
            class="mx-auto mt-2 text-center text-rrblue-800 underline text-sm"
          >
            Learn more
          </a>
          <nav class="mt-5 flex-1 px-4 bg-white space-y-3">
            <p
              v-for="metric in metrics"
              :key="metric"
              class="text-sm text-rrgrey-800"
            >
              {{ metric }}
            </p>
          </nav>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const metrics = [
  "Deployment frequency",
  "Time to restore service",
  "Lead time for changes",
  "Change failure rate",
];
</script>
