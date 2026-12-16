<script setup>
import { computed } from 'vue'

const props = defineProps({
  completedTasks: { type: Number, required: true },
  totalTasks: { type: Number, required: true },
})

const progressMax = computed(() => Math.max(props.totalTasks, 1))
const progress = computed(() => Math.round((props.completedTasks / progressMax.value) * 100))
</script>

<template>
  <section class="progress-card" aria-labelledby="progress-title">
    <div class="progress-heading">
      <h2 id="progress-title">今日进度</h2>
      <span class="progress-percent" aria-hidden="true">{{ progress }}<small>%</small></span>
    </div>
    <progress
      :value="completedTasks"
      :max="progressMax"
      aria-labelledby="progress-title"
    ></progress>
    <p>已完成 <strong>{{ completedTasks }}</strong> / {{ totalTasks }} 项任务</p>
  </section>
</template>

<style scoped>
.progress-card {
  margin-bottom: 31px;
  padding: 18px 23px 16px;
  border: 1px solid #eddcd2;
  border-radius: 13px;
  background: #f8eee8;
}

.progress-heading {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 10px;
}

.progress-heading h2 {
  margin: 0;
  font-size: 15px;
  font-weight: 700;
}

.progress-percent {
  color: var(--accent);
  font-size: 28px;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  line-height: 1;
}

.progress-percent small {
  margin-left: 2px;
  font-size: 14px;
}

.progress-card progress {
  display: block;
  width: 100%;
  height: 7px;
  overflow: hidden;
  appearance: none;
  border: 0;
  border-radius: 99px;
  background: #ead8ce;
  color: var(--accent);
}

.progress-card progress::-webkit-progress-bar {
  border-radius: 99px;
  background: #ead8ce;
}

.progress-card progress::-webkit-progress-value {
  border-radius: 99px;
  background: var(--accent);
}

.progress-card progress::-moz-progress-bar {
  border-radius: 99px;
  background: var(--accent);
}

.progress-card p {
  margin: 9px 0 0;
  color: #6c5248;
  font-size: 13px;
}
</style>
