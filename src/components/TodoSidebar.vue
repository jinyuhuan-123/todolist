<script setup>
defineProps({
  sections: { type: Array, required: true },
  totalTasks: { type: Number, required: true },
})
</script>

<template>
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
</template>

<style scoped>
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
.nav-completed::after {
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

@media (max-width: 720px) {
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
}
</style>
