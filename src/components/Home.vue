<script setup lang="ts">
import IconGithub from './icons/IconGithub.vue'
import IconLinkedin from './icons/IconLinkedin.vue'
import IconGmail from './icons/IconGmail.vue'
import IconVue from './icons/IconVue.vue'
import IconReact from './icons/IconReact.vue'
import IconTypescript from './icons/IconTypescript.vue'
import IconTailwind from './icons/IconTailwind.vue'
import IconHtml from './icons/IconHtml.vue'
import IconCss from './icons/IconCss.vue'
import IconJavascript from './icons/IconJavascript.vue'
import IconGit from './icons/IconGit.vue'
import IconBootstrap from './icons/IconBootstrap.vue'
import IconElement from './icons/IconElement.vue'
import IconVite from './icons/IconVite.vue'
import IconNode from './icons/IconNode.vue'

// Served from public/resume.pdf; BASE_URL keeps the path correct under /my-portfolio/.
const resumeUrl = `${import.meta.env.BASE_URL}resume.pdf`

const socials = [
  { label: 'GitHub', href: 'https://github.com/MostafaFathy367', icon: IconGithub, external: true },
  {
    label: 'LinkedIn',
    href: 'https://www.linkedin.com/in/mostafaafathy',
    icon: IconLinkedin,
    external: true,
  },
  { label: 'Email', href: 'mailto:mostafa.fathy367@gmail.com', icon: IconGmail, external: false },
]

const skills = [
  { name: 'Vue', icon: IconVue },
  { name: 'React', icon: IconReact },
  { name: 'TypeScript', icon: IconTypescript },
  { name: 'JavaScript', icon: IconJavascript },
  { name: 'HTML', icon: IconHtml },
  { name: 'CSS', icon: IconCss },
  { name: 'Tailwind CSS', icon: IconTailwind },
  { name: 'Element Plus', icon: IconElement },
  { name: 'Bootstrap', icon: IconBootstrap },
  { name: 'Vite', icon: IconVite },
  { name: 'Node.js', icon: IconNode },
  { name: 'Git', icon: IconGit },
]
</script>

<template>
  <section id="home" class="hero">
    <div class="section hero-inner">
      <p class="eyebrow">Frontend Developer</p>
      <h1 class="hero-title">Mostafa Fathy</h1>
      <p class="hero-lead">
        I build web interfaces with Vue, React and TypeScript. Four years of production work:
        dashboards, storefronts and editor tooling, plus the small details that make a UI feel
        finished.
      </p>
      <div class="hero-actions">
        <a class="btn btn-primary" :href="resumeUrl" target="_blank" rel="noopener">
          Download resume
        </a>
        <div class="socials">
          <a
            v-for="social in socials"
            :key="social.label"
            class="icon-btn"
            :href="social.href"
            :target="social.external ? '_blank' : undefined"
            :rel="social.external ? 'noopener' : undefined"
            :aria-label="social.label"
          >
            <component :is="social.icon" />
          </a>
        </div>
      </div>
    </div>

    <div class="marquee" aria-label="Tools and technologies">
      <div class="marquee-track">
        <div v-for="copy in 2" :key="copy" class="marquee-group" :aria-hidden="copy === 2">
          <span v-for="skill in skills" :key="skill.name" class="skill">
            <component :is="skill.icon" />
            <span>{{ skill.name }}</span>
          </span>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  padding: 4.5rem 0 3rem;
}

.hero-inner {
  max-width: var(--max);
}

.hero-title {
  margin-top: 0.75rem;
  font-size: clamp(2.8rem, 8vw, 4.6rem);
  font-weight: 600;
  letter-spacing: -0.035em;
  line-height: 1.05;
}

.hero-lead {
  margin-top: 1.35rem;
  max-width: 60ch;
  font-size: clamp(1.02rem, 2vw, 1.2rem);
  color: var(--muted);
}

.hero-actions {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
  margin-top: 2.25rem;
}

.socials {
  display: flex;
  gap: 0.6rem;
}

.icon-btn {
  display: grid;
  place-items: center;
  width: 46px;
  height: 46px;
  border-radius: 999px;
  border: 1px solid var(--border);
  color: var(--muted);
  transition: color 0.15s ease, border-color 0.15s ease, transform 0.15s ease;
}

.icon-btn:hover {
  color: var(--text);
  border-color: rgba(255, 255, 255, 0.28);
  transform: translateY(-1px);
}

.icon-btn :deep(svg) {
  width: 20px;
  height: 20px;
  fill: currentColor;
}

.marquee {
  margin-top: 4rem;
  padding: 1.1rem 0;
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
  overflow: hidden;
  -webkit-mask-image: linear-gradient(to right, transparent, #000 8%, #000 92%, transparent);
  mask-image: linear-gradient(to right, transparent, #000 8%, #000 92%, transparent);
}

.marquee-track {
  display: flex;
  width: max-content;
  animation: marquee 38s linear infinite;
}

.marquee:hover .marquee-track {
  animation-play-state: paused;
}

.marquee-group {
  display: flex;
  gap: 2.75rem;
  padding-right: 2.75rem;
}

.skill {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  color: var(--muted);
  font-size: 0.95rem;
  white-space: nowrap;
}

.skill :deep(svg) {
  width: 26px;
  height: 26px;
}

@keyframes marquee {
  from {
    transform: translateX(0);
  }

  to {
    transform: translateX(-50%);
  }
}

@media (max-width: 640px) {
  .hero {
    padding: 2.75rem 0 2rem;
  }

  .marquee {
    margin-top: 2.75rem;
  }

  .marquee-group {
    gap: 1.9rem;
    padding-right: 1.9rem;
  }
}
</style>
