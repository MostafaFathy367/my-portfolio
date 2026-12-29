<script setup lang="ts">
import { computed, reactive } from 'vue'

const email = 'mostafa.fathy367@gmail.com'

const form = reactive({
  name: '',
  email: '',
  message: '',
})

// A plain mailto: no service, no keys, nothing that can fail silently. The
// visitor's own mail app opens with the message already written.
const mailtoHref = computed(() => {
  const subject = form.name ? `Portfolio message from ${form.name}` : 'Portfolio message'
  const body = [form.message, '', form.name, form.email].filter(Boolean).join('\n')
  return `mailto:${email}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
})

const submit = () => {
  window.location.href = mailtoHref.value
}
</script>

<template>
  <section id="contact" class="contact">
    <div class="section">
      <div class="section-head">
        <h2 class="section-title">Let's talk</h2>
        <p class="section-sub">
          Open to frontend roles and freelance work. Send a message, or write to
          <a class="inline-link" :href="`mailto:${email}`">{{ email }}</a> directly.
        </p>
      </div>

      <div class="contact-grid">
        <form class="form" @submit.prevent="submit">
          <label class="field">
            <span>Name</span>
            <input v-model="form.name" type="text" name="name" autocomplete="name" required />
          </label>
          <label class="field">
            <span>Email</span>
            <input v-model="form.email" type="email" name="email" autocomplete="email" required />
          </label>
          <label class="field">
            <span>Message</span>
            <textarea v-model="form.message" name="message" rows="5" required></textarea>
          </label>
          <button class="btn btn-primary" type="submit">Send message</button>
          <p class="form-hint">This opens your email app with the message ready to send.</p>
        </form>

        <aside class="card">
          <h3 class="card-title">Elsewhere</h3>
          <ul class="links">
            <li>
              <a href="https://github.com/MostafaFathy367" target="_blank" rel="noopener">
                github.com/MostafaFathy367
              </a>
            </li>
            <li>
              <a href="https://www.linkedin.com/in/mostafaafathy" target="_blank" rel="noopener">
                linkedin.com/in/mostafaafathy
              </a>
            </li>
            <li>
              <a :href="`mailto:${email}`">{{ email }}</a>
            </li>
          </ul>
        </aside>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact {
  padding: 4.5rem 0 5rem;
}

.contact-grid {
  display: grid;
  grid-template-columns: 1.35fr 1fr;
  gap: 1.5rem;
  align-items: start;
}

.form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  font-size: 0.85rem;
  color: var(--muted);
}

.field input,
.field textarea {
  font: inherit;
  font-size: 0.95rem;
  color: var(--text);
  background: var(--panel);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 0.7rem 0.85rem;
  resize: vertical;
  transition: border-color 0.15s ease;
}

.field input:focus,
.field textarea:focus {
  outline: none;
  border-color: rgba(164, 118, 255, 0.6);
}

.form .btn {
  align-self: flex-start;
}

.form-hint {
  color: var(--muted);
  font-size: 0.8rem;
}

.card {
  background: var(--panel);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 1.35rem;
}

.card-title {
  font-size: 1rem;
  font-weight: 600;
  margin-bottom: 0.9rem;
}

.links {
  display: flex;
  flex-direction: column;
  gap: 0.65rem;
  font-size: 0.92rem;
  color: var(--muted);
}

.links a:hover,
.inline-link:hover {
  color: var(--accent-soft);
}

.inline-link {
  color: var(--text);
  border-bottom: 1px solid rgba(255, 255, 255, 0.25);
}

@media (max-width: 820px) {
  .contact-grid {
    grid-template-columns: 1fr;
  }

  .contact {
    padding: 3rem 0 3.5rem;
  }
}
</style>
