<!--
  Komponentenname: ChartTemplate.vue
  Dient als generisches Template bzw. Container-Komponente für verschiedene Diagramme.
  Kapselt die Grundstruktur und bietet Platz für dynamische Inhalte (Charts).
-->
<template>
  <div class="chart-template">
    <!-- Chart-Inhalt -->
    <div class="chart-template-content">
      <slot></slot>
    </div>
  </div>
</template>

<script setup lang="ts">
// Keine Logik, dient nur als Layout-Wrapper
</script>

<style scoped>
.chart-template {
  display: flex;
  flex-direction: column;
  align-items: stretch;
  padding: 1rem;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.chart-template-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.chart-template-content {
  flex: 1;
}
</style>