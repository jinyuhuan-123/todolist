<script setup>
defineProps({
  task: { type: Object, required: true },
  completed: Boolean,
})

const emit = defineEmits(['remove'])
</script>

<template>
  <li class="task" :class="{ 'is-completed': completed }">
    <span class="task-status" aria-hidden="true"></span>
    <span class="task-title">{{ task.title }}</span>
    <span class="task-details">
      <span class="tag" :class="`tag-${task.color}`">{{ task.category }}</span>
      <time v-if="task.time" class="task-time" :datetime="task.time">{{ task.time }}</time>
    </span>
    <button
      class="task-delete"
      type="button"
      :aria-label="`删除任务：${task.title}`"
      @click="emit('remove', task.id)"
    >
      删除
    </button>
  </li>
</template>

<style scoped>
.task {
  display: grid;
  grid-template-columns: 20px minmax(0, 1fr) auto 44px;
  min-height: 58px;
  align-items: center;
  gap: 13px;
  padding: 10px 18px;
}

.task + .task {
  border-top: 1px solid var(--line);
}

.task-status {
  display: grid;
  width: 19px;
  height: 19px;
  place-items: center;
  border: 1.5px solid #a6a399;
  border-radius: 50%;
}

.task-title {
  font-weight: 600;
  overflow-wrap: anywhere;
}

.task-details {
  display: grid;
  grid-template-columns: auto 48px;
  align-items: center;
  gap: 13px;
}

.tag {
  padding: 3px 8px;
  border-radius: 5px;
  font-size: 12px;
  white-space: nowrap;
}

.tag-peach {
  background: #f5e6db;
  color: #814b31;
}

.tag-lavender {
  background: #eee9f5;
  color: #644f7e;
}

.tag-sage {
  background: #e7eee2;
  color: #4c6246;
}

.task-time {
  color: var(--muted);
  font-size: 13px;
  font-variant-numeric: tabular-nums;
  text-align: right;
}

.task-delete {
  min-width: 44px;
  min-height: 44px;
  padding: 4px;
  border: 0;
  border-radius: 6px;
  background: transparent;
  color: var(--accent);
  font: inherit;
  font-size: 13px;
  cursor: pointer;
}

.task-delete:hover {
  background: #f8eee8;
}

.task-delete:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}

.is-completed .task-status {
  border-color: #49624d;
  background: #49624d;
  color: #fff;
}

.is-completed .task-title {
  color: var(--muted);
  font-weight: 400;
  text-decoration: line-through;
}

.is-completed .task-status::after {
  width: 10px;
  height: 6px;
  margin-top: -2px;
  border-bottom: 2px solid currentColor;
  border-left: 2px solid currentColor;
  content: '';
  transform: rotate(-45deg);
}

@media (max-width: 720px) {
  .task {
    grid-template-columns: 19px minmax(0, 1fr) auto 44px;
    gap: 8px;
    padding-inline: 11px;
  }

  .task-details {
    grid-template-columns: auto 37px;
    gap: 8px;
  }
}

@media (max-width: 480px) {
  .task {
    grid-template-columns: 19px minmax(0, 1fr) 44px;
    row-gap: 4px;
  }

  .task-details {
    display: flex;
    grid-column: 2;
    grid-row: 2;
  }

  .task-delete {
    grid-column: 3;
    grid-row: 1 / span 2;
  }
}
</style>
