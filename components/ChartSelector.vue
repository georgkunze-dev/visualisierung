<!--
  Komponentenname: ChartSelector.vue
  Dient als Auswahlkomponente, um zwischen verschiedenen Diagrammtypen
  (Liniendiagramm und Kartenvisualisierung) umzuschalten.
  Stellt die Logik für das Umschalten bereit und rendert je nach Auswahl
  die entsprechende Child-Komponente.
-->
<template>
  <!-- Buttons zur Auswahl des Diagrammtypens-->
  <div class="controls">
    <button
      v-for="chart in chartTypes"
      :key="chart.key"
      class="control-button"
      :class="chart.buttonClass"
      :disabled="modelValue.key === chart.key"
      @click="$emit('update:modelValue', chart)"
    >
      {{ chart.label }}
    </button>
  </div>
</template>

<script setup lang="ts">
// Liste möglicher Diagrammtypen (Key, Label, Komponente, Button-Klasse)
defineProps<{
  chartTypes: ReadonlyArray<{
    key: string;
    label: string;
    component: any;
    buttonClass: string;
  }>;
  // Aktuell ausgewählter Diagrammtyp
  modelValue: {
    key: string;
    label: string;
    component: any;
    buttonClass: string;
  };
}>();

// Event zum Aktualisieren von modelValue
defineEmits(["update:modelValue"]);
</script>

<style scoped>
@import "@/assets/styles/chart-styles.css";

.controls {
  padding: 20px 0;
}
</style>