<!--
  Komponentenname: AppHeader.vue
  Definiert den Kopfbereich der Anwendung mit Titel und Tagline
-->
<template>
  <header class="app-header">
    <div class="header-content">
      <div class="logo-container">
        <h1 class="site-title">Künstliche Intelligenz</h1>
        <p class="site-tagline">Interesse bei der Google-Suche</p>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">

</script>

<style scoped>
.app-header {
  background-color: #ffffff;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  padding: 1rem 0;
  transition: transform 0.3s ease;
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.logo-container {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.site-title {
  margin: 0;
  font-size: 1.8rem;
  color: #0EA5A6;
  font-weight: 700;
}

.site-tagline {
  margin-top: -10px;
  font-size: 0.9rem;
  color: #6c757d;
  font-style: italic;
}

@media screen and (min-width: 768px) {
  .header-content {
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
  }

  .logo-container {
    align-items: flex-start;
  }
}
</style>
