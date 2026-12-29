<script setup lang="ts">
const base = import.meta.env.BASE_URL
const imageUrl = (file: string) => `${base}projects/${file}`

const projects = [
  {
    name: 'GEMSTORE',
    description:
      'An Arabic-first (RTL) storefront: a promo hero carousel, a product grid with prices and categories, and a cart in the header. Everything is built from reusable Vue components.',
    stack: ['Vue 3', 'Pinia', 'Element Plus', 'Tailwind'],
    image: 'gemstore.png',
    live: 'https://e-commerce-three-murex-33.vercel.app/',
    code: 'https://github.com/MostafaFathy367/e-commerce',
  },
  {
    name: 'Bundle Builder',
    description:
      'A four-step security-system builder: variant-aware product cards, quantity steppers and a review panel that recalculates savings and totals on every change, with the cart saved locally.',
    stack: ['React 19', 'TypeScript', 'Zustand', 'Tailwind'],
    image: 'bundle-builder.png',
    live: 'https://bundle-builder-pi.vercel.app/',
    code: 'https://github.com/MostafaFathy367/bundle-builder',
  },
  {
    name: 'WYSIWYG Editor',
    description:
      'A rich-text editor built on Draft.js with controlled, uncontrolled and custom-toolbar variants, live serialized output and a save step. Written in TypeScript on Next.js.',
    stack: ['React', 'TypeScript', 'Next.js', 'Draft.js'],
    image: 'wysiwyg-editor.png',
    live: 'https://wysiwyg-editor-pink.vercel.app/',
    code: 'https://github.com/MostafaFathy367/wysiwyg-editor',
  },
]
</script>

<template>
  <section id="projects" class="projects">
    <div class="section">
      <div class="section-head">
        <h2 class="section-title">Selected work</h2>
        <p class="section-sub">
          Three apps you can open and use right now. Each one ships a live demo and the source.
        </p>
      </div>

      <div class="grid">
        <article v-for="project in projects" :key="project.name" class="card">
          <a
            class="card-media"
            :href="project.live"
            target="_blank"
            rel="noopener"
            :aria-label="`Open the ${project.name} live demo`"
          >
            <img
              :src="imageUrl(project.image)"
              :alt="`${project.name} running in a browser`"
              width="1080"
              height="675"
              loading="lazy"
            />
          </a>
          <div class="card-body">
            <h3 class="card-title">{{ project.name }}</h3>
            <p class="card-desc">{{ project.description }}</p>
            <ul class="chips">
              <li v-for="tech in project.stack" :key="tech">{{ tech }}</li>
            </ul>
            <div class="card-links">
              <a :href="project.live" target="_blank" rel="noopener">Live demo ↗</a>
              <a :href="project.code" target="_blank" rel="noopener">Code ↗</a>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.projects {
  padding: 4.5rem 0;
}

.grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.5rem;
}

.card {
  display: flex;
  flex-direction: column;
  background: var(--panel);
  border: 1px solid var(--border);
  border-radius: 16px;
  overflow: hidden;
  transition: transform 0.2s ease, border-color 0.2s ease;
}

.card:hover {
  transform: translateY(-4px);
  border-color: rgba(164, 118, 255, 0.4);
}

.card-media {
  display: block;
  aspect-ratio: 16 / 10;
  background: var(--panel-2);
  border-bottom: 1px solid var(--border);
}

.card-media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top center;
}

.card-body {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  padding: 1.25rem;
  flex: 1;
}

.card-title {
  font-size: 1.1rem;
  font-weight: 600;
  letter-spacing: -0.01em;
}

.card-desc {
  color: var(--muted);
  font-size: 0.92rem;
  line-height: 1.6;
  flex: 1;
}

.chips {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

.chips li {
  padding: 0.2rem 0.6rem;
  border-radius: 999px;
  border: 1px solid var(--border);
  color: var(--accent-soft);
  font-size: 0.74rem;
  letter-spacing: 0.02em;
}

.card-links {
  display: flex;
  gap: 1.1rem;
  margin-top: 0.35rem;
  font-size: 0.9rem;
  font-weight: 500;
}

.card-links a {
  color: var(--text);
  border-bottom: 1px solid rgba(255, 255, 255, 0.25);
  padding-bottom: 1px;
}

.card-links a:hover {
  color: var(--accent-soft);
  border-bottom-color: var(--accent-soft);
}

@media (max-width: 900px) {
  .grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 640px) {
  .projects {
    padding: 3rem 0;
  }

  .grid {
    grid-template-columns: 1fr;
  }
}
</style>
