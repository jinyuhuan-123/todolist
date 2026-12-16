<script setup>
import { ref } from 'vue'

const props = defineProps({
  categories: { type: Array, required: true },
})

const emit = defineEmits(['add'])
const titleInput = ref(null)
const title = ref('')
const category = ref(props.categories[0])
const time = ref('')
const titleError = ref(false)

function submitTask(event) {
  const trimmedTitle = title.value.trim()
  if (!trimmedTitle) {
    titleError.value = true
    titleInput.value?.focus()
    return
  }

  if (!event.currentTarget.reportValidity()) return

  emit('add', { title: trimmedTitle, category: category.value, time: time.value })
  title.value = ''
  category.value = props.categories[0]
  time.value = ''
  titleError.value = false
  titleInput.value?.focus()
}
</script>

<template>
  <form class="todo-form" aria-label="添加任务" novalidate @submit.prevent="submitTask">
    <label class="field title-field">
      <span>任务名称</span>
      <input
        ref="titleInput"
        v-model="title"
        type="text"
        placeholder="输入待办事项"
        required
        :aria-invalid="titleError || undefined"
        :aria-describedby="titleError ? 'task-title-error' : undefined"
        @input="titleError = false"
      />
    </label>

    <label class="field">
      <span>分类</span>
      <select v-model="category">
        <option v-for="option in categories" :key="option" :value="option">{{ option }}</option>
      </select>
    </label>

    <label class="field">
      <span>时间（选填）</span>
      <input v-model="time" type="time" />
    </label>

    <button type="submit">添加任务</button>

    <p v-if="titleError" id="task-title-error" class="form-error" role="alert">请输入任务名称。</p>
  </form>
</template>

<style scoped>
.todo-form {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 88px 140px auto;
  align-items: end;
  gap: 10px;
  padding: 14px 16px 16px;
  border: 1px solid var(--line);
  border-radius: 12px;
  background: #fffefa;
}

.field {
  display: grid;
  min-width: 0;
  gap: 5px;
  color: var(--muted);
  font-size: 13px;
  font-weight: 600;
}

.field input,
.field select,
.todo-form button {
  width: 100%;
  min-width: 0;
  min-height: 44px;
  border-radius: 7px;
  font: inherit;
}

.field input,
.field select {
  padding: 7px 9px;
  border: 1px solid #d9d6cd;
  background: #fff;
  color: var(--ink);
  font-size: 16px;
  font-weight: 400;
}

.todo-form button {
  padding: 7px 14px;
  border: 1px solid transparent;
  background: var(--accent);
  color: #fff;
  font-weight: 700;
  white-space: nowrap;
  cursor: pointer;
}

.todo-form button:hover {
  background: #913827;
}

.todo-form :focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}

.field input[aria-invalid='true'] {
  border-color: var(--accent);
}

.form-error {
  grid-column: 1 / -1;
  margin: 0;
  color: var(--accent);
  font-size: 13px;
}

@media (max-width: 900px) {
  .todo-form {
    grid-template-columns: minmax(0, 1fr) minmax(0, 1.35fr) auto;
  }

  .title-field {
    grid-column: 1 / -1;
  }
}

@media (max-width: 390px) {
  .todo-form {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .todo-form button {
    grid-column: 1 / -1;
  }
}
</style>
