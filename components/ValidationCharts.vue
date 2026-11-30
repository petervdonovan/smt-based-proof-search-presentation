<script setup>
import plotlyUrl from '../assets/staff-validation/plotly.min.js?url'
import summaryHtml from '../assets/staff-validation/summary.html?raw'
import timingsHtml from '../assets/staff-validation/timings.html?raw'

defineProps({
  section: { type: String, required: true },
  title: { type: String, required: true },
})

const reports = {
  summary: summaryHtml.replace('src="./plotly.min.js"', `src="${plotlyUrl}"`),
  timings: timingsHtml.replace('src="./plotly.min.js"', `src="${plotlyUrl}"`),
}
</script>

<template>
  <iframe :srcdoc="reports[section]" :title="title" class="h-[402px] w-full border-0" />
</template>
