<script setup>
import { nextTick, useTemplateRef } from 'vue'
import TodoItem from './TodoItem.vue'

const props = defineProps({
  section: { type: Object, required: true },
  categories: { type: Array, required: true },
})

const emit = defineEmits(['edit', 'remove'])
const heading = useTemplateRef('heading')
const list = useTemplateRef('list')

async function removeTask(id) {
  const index = props.section.tasks.findIndex((task) => task.id === id)
  emit('remove', id)

  await nextTick()
  const buttons = list.value?.querySelectorAll('.task-delete')
  const focusTarget = buttons?.[index] ?? buttons?.[index - 1] ?? heading.value
  focusTarget?.focus()
}
</script>

<template>
  <section
    :id="section.id"
    class="task-section"
    :aria-labelledby="`${section.id}-title`"
  >
    <h2 :id="`${section.id}-title`" ref="heading" class="section-title" tabindex="-1">
      {{ section.title }} <span>{{ section.tasks.length }}</span>
    </h2>
    <ul v-if="section.tasks.length" ref="list" class="task-list">
      <TodoItem
        v-for="task in section.tasks"
        :key="task.id"
        :task="task"
        :categories="categories"
        :completed="section.id === 'completed'"
        @edit="emit('edit', $event)"
        @remove="removeTask"
      />
    </ul>
    <p v-else class="empty-list">暂无{{ section.title }}的任务</p>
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

.task-list,
.empty-list {
  margin: 0;
  border: 1px solid var(--line);
  border-radius: 12px;
  background: #fffefa;
}

.task-list {
  padding: 0;
  list-style: none;
}

.empty-list {
  padding: 16px 18px;
  color: var(--muted);
}
</style>
