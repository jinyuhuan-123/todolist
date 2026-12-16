<script setup>
import { computed, ref } from 'vue'
import TodoForm from './components/TodoForm.vue'
import TodoProgress from './components/TodoProgress.vue'
import TodoSection from './components/TodoSection.vue'
import TodoSidebar from './components/TodoSidebar.vue'

const categoryColors = { 生活: 'sage', 工作: 'peach', 学习: 'lavender' }
const categories = Object.keys(categoryColors)
const storageKey = 'todolist.tasks'
const legacyStorageKey = 'todolist.addedTasks'
const exampleTasks = [
  { id: 1, title: '整理本周的项目资料', category: '工作', color: 'peach', time: '10:30' },
  { id: 2, title: '复习 Vue 组件基础', category: '学习', color: 'lavender', time: '14:00' },
  { id: 3, title: '给书桌上的绿植浇水', category: '生活', color: 'sage', time: '18:30' },
  { id: 4, title: '阅读 20 分钟', category: '学习', color: 'lavender', time: '09:20', completed: true },
  { id: 5, title: '列出今天的三件要事', category: '生活', color: 'sage', time: '08:30', completed: true },
]

const tasks = ref(readStoredTasks(storageKey) ?? [
  ...(readStoredTasks(legacyStorageKey) ?? []),
  ...exampleTasks,
])
let hasUnsavedChanges = false

const pendingTasks = computed(() => tasks.value.filter((task) => !task.completed))
const completedTasks = computed(() => tasks.value.filter((task) => task.completed))

const sections = computed(() => [
  { id: 'pending', title: '待完成', tasks: pendingTasks.value },
  { id: 'completed', title: '已完成', tasks: completedTasks.value },
])

function readStoredTasks(key) {
  try {
    const savedTasks = JSON.parse(window.localStorage.getItem(key))
    if (!Array.isArray(savedTasks)) return null

    return savedTasks.filter((task) => (
      task &&
      typeof task.title === 'string' &&
      (typeof task.id === 'string' || typeof task.id === 'number')
    ))
  } catch {
    return null
  }
}

function updateTasks(update) {
  const savedTasks = hasUnsavedChanges ? null : readStoredTasks(storageKey)
  tasks.value = update(savedTasks ?? tasks.value)

  hasUnsavedChanges = true
  try {
    window.localStorage.setItem(storageKey, JSON.stringify(tasks.value))
    hasUnsavedChanges = false
    window.localStorage.removeItem(legacyStorageKey)
  } catch {
    // The visible list stays usable when browser storage is unavailable.
  }
}

function addTask({ title, category, time }) {
  const task = {
    id: `${Date.now()}-${Math.random().toString(36).slice(2)}`,
    title,
    category,
    color: categoryColors[category],
    time,
  }
  updateTasks((currentTasks) => [task, ...currentTasks])
}

function removeTask(id) {
  updateTasks((currentTasks) => currentTasks.filter((task) => task.id !== id))
}

function editTask({ id, title, category, time }) {
  updateTasks((currentTasks) => currentTasks.map((task) => {
    if (task.id !== id) return task

    return { ...task, title, category, color: categoryColors[category], time }
  }))
}
</script>

<template>
  <div class="planner" lang="zh-CN">
    <TodoSidebar :sections="sections" :total-tasks="tasks.length" />

    <main id="today" class="main">
      <div class="content">
        <header class="page-header">
          <time class="date" datetime="2026-12-16">12 月 16 日<span aria-hidden="true"> · </span>星期三</time>
          <h1>今日待办</h1>
        </header>

        <TodoProgress :completed-tasks="completedTasks.length" :total-tasks="tasks.length" />

        <TodoForm :categories="categories" @save="addTask" />

        <TodoSection
          v-for="section in sections"
          :key="section.id"
          :section="section"
          :categories="categories"
          @edit="editTask"
          @remove="removeTask"
        />
      </div>
    </main>
  </div>
</template>

<style scoped>
:global(body) {
  margin: 0;
  background: #faf9f6;
}

.planner {
  --ink: #282b24;
  --muted: #65665d;
  --line: #e8e5dd;
  --accent: #a4402d;
  display: grid;
  grid-template-columns: 236px minmax(0, 1fr);
  min-height: 100vh;
  color: var(--ink);
  font-family: 'Inter', 'PingFang SC', 'Microsoft YaHei', sans-serif;
  font-size: 15px;
  line-height: 1.5;
}

.planner :deep(*),
.planner :deep(*::before),
.planner :deep(*::after) {
  box-sizing: border-box;
}

.main {
  padding: 60px clamp(24px, 6vw, 96px) 64px;
}

.content {
  width: min(100%, 780px);
  margin-inline: auto;
}

.page-header {
  margin-bottom: 26px;
}

.date {
  display: block;
  margin-bottom: 6px;
  color: var(--accent);
  font-size: 14px;
  font-weight: 600;
  letter-spacing: 0.04em;
}

.page-header h1 {
  margin: 0;
  font-size: clamp(34px, 4.5vw, 52px);
  font-weight: 750;
  letter-spacing: -0.035em;
  line-height: 1.2;
}

@media (max-width: 720px) {
  .planner {
    grid-template-columns: minmax(0, 1fr);
  }

  .main {
    padding: 28px 18px 36px;
  }
}
</style>
