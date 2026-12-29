<template>
  <footer class="footer">
    <div class="section footer-inner">
      <p>© {{ new Date().getFullYear() }} Mostafa Fathy</p>
      <p>
        Built with Vue 3 and Vite ·
        <a href="https://github.com/MostafaFathy367/my-portfolio" target="_blank" rel="noopener">
          source
        </a>
      </p>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  border-top: 1px solid var(--border);
  padding: 1.5rem 0;
  color: var(--muted);
  font-size: 0.85rem;
}

.footer-inner {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  flex-wrap: wrap;
}

.footer a {
  border-bottom: 1px solid rgba(255, 255, 255, 0.25);
}

.footer a:hover {
  color: var(--accent-soft);
}
</style>
