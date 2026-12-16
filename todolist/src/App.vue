<script setup>
const sections = [
  {
    id: 'pending',
    title: '待完成',
    tasks: [
      { id: 1, title: '整理本周的项目资料', category: '工作', color: 'peach', time: '10:30' },
      { id: 2, title: '复习 Vue 组件基础', category: '学习', color: 'lavender', time: '14:00' },
      { id: 3, title: '给书桌上的绿植浇水', category: '生活', color: 'sage', time: '18:30' },
    ],
  },
  {
    id: 'completed',
    title: '已完成',
    tasks: [
      { id: 4, title: '阅读 20 分钟', category: '学习', color: 'lavender', time: '09:20' },
      { id: 5, title: '列出今天的三件要事', category: '生活', color: 'sage', time: '08:30' },
    ],
  },
]

const completedTasks = sections[1].tasks.length
const totalTasks = sections.reduce((total, section) => total + section.tasks.length, 0)
const progress = Math.round((completedTasks / totalTasks) * 100)
</script>

<template>
  <div class="planner" lang="zh-CN">
    <aside class="sidebar">
      <a class="brand" href="#today">
        <span class="brand-mark" aria-hidden="true"></span>
        <span>日程清单</span>
      </a>

      <nav class="navigation" aria-label="清单导航">
        <a class="nav-link nav-overview" href="#today">
          <span class="nav-icon calendar-icon" aria-hidden="true"></span>
          <span>今天</span>
          <span class="nav-count">{{ totalTasks }}</span>
        </a>
        <a v-for="section in sections" :key="section.id" class="nav-link" :href="`#${section.id}`">
          <span class="nav-icon" :class="`nav-${section.id}`" aria-hidden="true"></span>
          <span>{{ section.title }}</span>
          <span class="nav-count">{{ section.tasks.length }}</span>
        </a>
      </nav>
    </aside>

    <main id="today" class="main">
      <div class="content">
        <header class="page-header">
          <time class="date" datetime="2026-12-16">12 月 16 日<span aria-hidden="true"> · </span>星期三</time>
          <h1>今日待办</h1>
        </header>

        <section class="progress-card" aria-labelledby="progress-title">
          <div class="progress-heading">
            <h2 id="progress-title">今日进度</h2>
            <span class="progress-percent" aria-hidden="true">{{ progress }}<small>%</small></span>
          </div>
          <progress :value="completedTasks" :max="totalTasks" aria-labelledby="progress-title"></progress>
          <p>已完成 <strong>{{ completedTasks }}</strong> / {{ totalTasks }} 项任务</p>
        </section>

        <section
          v-for="section in sections"
          :id="section.id"
          :key="section.id"
          class="task-section"
          :class="{ 'is-completed': section.id === 'completed' }"
          :aria-labelledby="`${section.id}-title`"
        >
          <h2 :id="`${section.id}-title`" class="section-title">
            {{ section.title }} <span>{{ section.tasks.length }}</span>
          </h2>
          <ul class="task-list">
            <li v-for="task in section.tasks" :key="task.id" class="task">
              <span class="task-status" aria-hidden="true"></span>
              <span class="task-title">{{ task.title }}</span>
              <span class="tag" :class="`tag-${task.color}`">{{ task.category }}</span>
              <time class="task-time" :datetime="task.time">{{ task.time }}</time>
            </li>
          </ul>
        </section>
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

.planner *,
.planner *::before,
.planner *::after {
  box-sizing: border-box;
}

.sidebar {
  position: sticky;
  top: 0;
  align-self: start;
  min-height: 100vh;
  padding: 34px 20px;
  border-right: 1px solid var(--line);
  background: #f4f2ec;
}

.brand {
  display: flex;
  align-items: center;
  gap: 11px;
  width: fit-content;
  margin: 0 0 49px 8px;
  color: var(--ink);
  font-size: 17px;
  font-weight: 700;
  text-decoration: none;
}

.brand-mark {
  display: grid;
  width: 34px;
  height: 34px;
  place-items: center;
  border-radius: 10px;
  background: var(--accent);
  color: #fff;
}

.brand-mark::after,
.nav-completed::after,
.is-completed .task-status::after {
  width: 10px;
  height: 6px;
  margin-top: -2px;
  border-bottom: 2px solid currentColor;
  border-left: 2px solid currentColor;
  content: '';
  transform: rotate(-45deg);
}

.navigation {
  display: grid;
  gap: 5px;
}

.nav-link {
  display: flex;
  min-height: 44px;
  align-items: center;
  gap: 10px;
  padding: 8px 12px;
  border-radius: 8px;
  color: var(--muted);
  text-decoration: none;
}

.nav-link:hover {
  background: #ebe8df;
  color: var(--ink);
}

.nav-link:focus-visible,
.brand:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 3px;
}

.nav-overview,
.nav-overview:hover {
  background: #f1e4dc;
  color: #913827;
  font-weight: 700;
}

.nav-icon {
  display: grid;
  width: 15px;
  height: 15px;
  flex: 0 0 15px;
  place-items: center;
  border: 1.5px solid currentColor;
  border-radius: 50%;
}

.calendar-icon {
  align-content: start;
  padding-top: 3px;
  border-radius: 3px;
}

.calendar-icon::after {
  width: 12px;
  border-top: 1.5px solid currentColor;
  content: '';
}

.nav-completed::after {
  width: 7px;
  height: 4px;
  border-width: 1.5px;
}

.nav-count {
  margin-left: auto;
  font-size: 13px;
  font-variant-numeric: tabular-nums;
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

.task {
  display: grid;
  grid-template-columns: 20px minmax(0, 1fr) auto 48px;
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

@media (max-width: 720px) {
  .planner {
    grid-template-columns: minmax(0, 1fr);
  }

  .sidebar {
    position: static;
    min-height: auto;
    padding: 14px 18px 10px;
    border-right: 0;
    border-bottom: 1px solid var(--line);
  }

  .brand {
    margin: 0 0 12px;
  }

  .navigation {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  .nav-link {
    justify-content: center;
    gap: 5px;
    padding-inline: 5px;
    font-size: 13px;
  }

  .nav-count {
    margin-left: 0;
  }

  .main {
    padding: 28px 18px 36px;
  }

  .task {
    grid-template-columns: 19px minmax(0, 1fr) auto 37px;
    gap: 8px;
    padding-inline: 11px;
  }
}
</style>
