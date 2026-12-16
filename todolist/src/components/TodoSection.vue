<script setup>
import TodoItem from './TodoItem.vue'

defineProps({
  section: { type: Object, required: true },
})
</script>

<template>
  <section
    :id="section.id"
    class="task-section"
    :aria-labelledby="`${section.id}-title`"
  >
    <h2 :id="`${section.id}-title`" class="section-title">
      {{ section.title }} <span>{{ section.tasks.length }}</span>
    </h2>
    <ul class="task-list">
      <TodoItem
        v-for="task in section.tasks"
        :key="task.id"
        :task="task"
        :completed="section.id === 'completed'"
      />
    </ul>
  </section>
</template>

<style scoped>
.task-section {
  margin-top: 26px;
  scroll-margin-top: 24px;
}

.section-title {
  display: flex;
  align-items: center;
  gap: 9px;
  margin: 0 0 11px;
  font-size: 19px;
  line-height: 1.4;
}

.section-title span {
  min-width: 23px;
  padding: 2px 5px;
  border-radius: 99px;
  background: #efede6;
  color: var(--muted);
  font-size: 12px;
  font-weight: 600;
  text-align: center;
}

.task-list {
  margin: 0;
  padding: 0;
  overflow: hidden;
  border: 1px solid var(--line);
  border-radius: 12px;
  background: #fffefa;
  list-style: none;
}
</style>
