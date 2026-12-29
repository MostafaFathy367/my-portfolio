<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'

const links = [
  { id: 'home', label: 'Home' },
  { id: 'projects', label: 'Projects' },
  { id: 'contact', label: 'Contact' },
]

const active = ref('home')
const scrolled = ref(false)
let observer: IntersectionObserver | undefined

const onScroll = () => {
  scrolled.value = window.scrollY > 8
}

onMounted(() => {
  onScroll()
  window.addEventListener('scroll', onScroll, { passive: true })

  // Sections are looked up by id, so a section that fails to mount can never
  // hand an undefined node to the observer.
  observer = new IntersectionObserver(
    (entries) => {
      const visible = entries
        .filter((entry) => entry.isIntersecting)
        .sort((a, b) => b.intersectionRatio - a.intersectionRatio)[0]
      if (visible) active.value = visible.target.id
    },
    { rootMargin: '-45% 0px -45% 0px', threshold: 0 },
  )

  links.forEach(({ id }) => {
    const el = document.getElementById(id)
    if (el) observer?.observe(el)
  })
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', onScroll)
  observer?.disconnect()
})
</script>

<template>
  <header class="nav-wrap" :class="{ scrolled }">
    <nav class="nav" aria-label="Main">
      <a
        v-for="link in links"
        :key="link.id"
        class="nav-link"
        :class="{ active: active === link.id }"
        :href="`#${link.id}`"
        :aria-current="active === link.id ? 'true' : undefined"
      >
        {{ link.label }}
      </a>
    </nav>
  </header>
</template>

<style scoped>
.nav-wrap {
  position: sticky;
  top: 0;
  z-index: 50;
  padding: 14px 24px;
  border-bottom: 1px solid transparent;
  transition: background 0.2s ease, border-color 0.2s ease, backdrop-filter 0.2s ease;
}

.nav-wrap.scrolled {
  background: rgba(10, 10, 13, 0.75);
  backdrop-filter: blur(14px);
  border-bottom-color: var(--border);
}

.nav {
  display: flex;
  justify-content: center;
  gap: 6px;
  max-width: var(--max);
  margin: 0 auto;
}

.nav-link {
  padding: 8px 18px;
  border-radius: 999px;
  color: var(--muted);
  font-size: 0.95rem;
  font-weight: 500;
  transition: color 0.15s ease, background 0.15s ease;
}

@media (hover: hover) {
  .nav-link:hover {
    color: var(--text);
    background: rgba(255, 255, 255, 0.06);
  }
}

.nav-link.active {
  color: var(--text);
  background: rgba(164, 118, 255, 0.16);
  box-shadow: inset 0 0 0 1px rgba(164, 118, 255, 0.35);
}

@media (max-width: 480px) {
  .nav-wrap {
    padding: 10px 12px;
  }

  .nav-link {
    padding: 8px 14px;
    font-size: 0.9rem;
  }
}
</style>
