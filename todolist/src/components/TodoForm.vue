<script setup>
import { onMounted, ref, useId } from 'vue'

const props = defineProps({
  categories: { type: Array, required: true },
  task: { type: Object, default: null },
})

const emit = defineEmits(['save', 'cancel'])
const titleInput = ref(null)
const title = ref(props.task?.title ?? '')
const category = ref(props.task?.category ?? props.categories[0])
const time = ref(props.task?.time ?? '')
const titleError = ref(false)
const titleErrorId = useId()

onMounted(() => {
  if (props.task) titleInput.value?.focus()
})

function submitTask(event) {
  const trimmedTitle = title.value.trim()
  if (!trimmedTitle) {
    titleError.value = true
    titleInput.value?.focus()
    return
  }

  if (!event.currentTarget.reportValidity()) return

  emit('save', { title: trimmedTitle, category: category.value, time: time.value })
  if (props.task) return

  title.value = ''
  category.value = props.categories[0]
  time.value = ''
  titleError.value = false
  titleInput.value?.focus()
}
</script>

<template>
  <form
    class="todo-form"
    :class="{ 'is-editing': task }"
    :aria-label="task ? '编辑任务' : '添加任务'"
    novalidate
    @submit.prevent="submitTask"
  >
    <label class="field title-field">
      <span>任务名称</span>
      <input
        ref="titleInput"
        v-model="title"
        type="text"
        placeholder="输入待办事项"
        required
        :aria-invalid="titleError || undefined"
        :aria-describedby="titleError ? titleErrorId : undefined"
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

    <div class="form-actions">
      <button type="submit">{{ task ? '保存修改' : '添加任务' }}</button>
      <button v-if="task" class="form-cancel" type="button" @click="emit('cancel')">取消</button>
    </div>

    <p v-if="titleError" :id="titleErrorId" class="form-error" role="alert">请输入任务名称。</p>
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

.todo-form.is-editing {
  grid-template-columns: minmax(0, 1fr) minmax(0, 1.35fr) auto;
}

.is-editing .title-field {
  grid-column: 1 / -1;
}

.form-actions {
  display: flex;
  gap: 8px;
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

.todo-form .form-cancel {
  border-color: var(--line);
  background: #fffefa;
  color: var(--muted);
}

.todo-form .form-cancel:hover {
  background: #efede6;
  color: var(--ink);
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

@media (max-width: 480px) {
  .todo-form.is-editing {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .is-editing .form-actions {
    grid-column: 1 / -1;
  }
}

@media (max-width: 390px) {
  .todo-form {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .form-actions {
    grid-column: 1 / -1;
  }
}
</style>
