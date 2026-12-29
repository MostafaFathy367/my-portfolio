<script setup lang="ts">
import { onMounted } from 'vue'
import Navbar from './components/Navbar.vue'
import Home from './components/Home.vue'
import Projects from './components/Projects.vue'
import Contact from './components/Contact.vue'
import SiteFooter from './components/SiteFooter.vue'

// Deep links such as /#projects arrive before the sections are mounted, so the
// browser's own jump finds nothing. Repeat it once the page exists.
onMounted(() => {
  const { hash } = window.location
  if (!hash || hash.length < 2) return
  const target = document.querySelector(hash)
  if (target) requestAnimationFrame(() => target.scrollIntoView({ block: 'start' }))
})
</script>

<template>
  <div class="page">
    <Navbar />
    <main>
      <Home />
      <Projects />
      <Contact />
    </main>
    <SiteFooter />
  </div>
</template>

<style scoped>
.page {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

main {
  flex: 1;
}
</style>
