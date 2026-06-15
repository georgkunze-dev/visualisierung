<!--
  Komponentenname: index.vue
  Start- bzw. Übersichtsseite der App. Rendert das Hauptlayout und bindet 
  die Diagramm-Komponenten ein (ChartSelector, LineChart, MapChart).
-->
<template>
  <div class="content-wrapper">
    <h1 class="content-title">Interesse in Deutschland am Thema Künstliche Intelligenz anhand der Websuche mit Google</h1>
    <h4>Was ist Künstliche Intelligenz?</h4>
    <p>
      Künstliche Intelligenz (KI) bezeichnet Systeme, die Aufgaben übernehmen, für die sonst menschliche Denkprozesse nötig wären: erkennen, verstehen, entscheiden, Inhalte erzeugen. Im Kern basiert moderne KI auf Maschinellem Lernen: Modelle werden mit großen Datenmengen trainiert, um statistische Zusammenhänge zu erfassen und daraus Vorhersagen oder passende Ausgaben für neue Eingaben abzuleiten. Dieses Lernen ist iterativ, mit weiterem Feedback, neuen Daten oder Feintuning verbessert sich die Qualität. Besonders leistungsfähig sind tief lernende neuronale Netze (Deep Learning), die komplexe Signale wie Sprache, Bilder oder Video verarbeiten; generative Modelle wiederum erzeugen selbst Inhalte, etwa Texte, Bilder oder Programmcode.
      <br><br>
      Im Alltag begegnet uns KI in Such- und Empfehlungssystemen, bei Sprachassistenten und Übersetzungen, in Chatbots, in der Bilderkennung von der Qualitätssicherung bis zur medizinischen Diagnostik, in Prognosen zu Nachfrage oder Auslastung sowie als Assistenz beim Schreiben, Recherchieren und Programmieren. Ihre Stärken liegen in der Skalierbarkeit und Geschwindigkeit sowie in der Fähigkeit, Muster in sehr großen Datenmengen zu entdecken und Routineaufgaben zu automatisieren.
      <br><br>
      Gleichzeitig hat KI Grenzen: Sie ist auf gute Daten angewiesen, kann Vorurteile der Trainingsdaten übernehmen und trifft Entscheidungen, die nicht immer transparent erklärbar sind; zudem reagieren Modelle empfindlich auf veränderte Datenräume. Deshalb gehören Datenschutz, Urheberrecht, Fairness und Sicherheit von Anfang an in die Gestaltung. Menschen behalten die Aufsicht und setzen Ergebnisse in den richtigen Kontext.
      <br><br>
      KI liefert nützliche Wahrscheinlichkeiten, keine Wahrheiten. Ihr Nutzen entsteht, wenn Datenqualität, Kontextwissen und verantwortliche Anwendung zusammenkommen.
      <br><br>
    </p>

    <h4>Einordnung von Künstlicher Intelligenz</h4>
    <p>
      Künstliche Intelligenz ist längst im Alltag angekommen, von Sprachassistenz bis Bildgeneratoren. Um die Aufmerksamkeit in der Bevölkerung greifbar zu machen, nutzen wir Google-Suchanfragen als Proxy: Wo viel gesucht wird, ist das Interesse hoch. Die hier gezeigten Werte beziehen sich auf Deutschland und sind als Index von 0 bis 100 skaliert. Damit lassen sich zeitliche Muster erkennen, Peaks einordnen, etwa rund um Produkteinführungen oder politische Debatten, und Entwicklungen über Wochen und Monate vergleichen. Wichtig ist dabei die Einordnung: Suchinteresse misst Aufmerksamkeit, nicht automatisch Nutzung, Kompetenz oder Zustimmung.
      <br><br>
      Die folgenden Visualisierungen zeigen das Suchinteresse an „Künstliche Intelligenz“ in Deutschland aus zwei Perspektiven: Das Liniendiagramm macht die zeitliche Entwicklung sichtbar, die Karte hebt regionale Unterschiede auf Ebene der Bundesländer hervor. Mit den Buttons kann jederzeit zwischen den beiden Darstellungen gewechselt werden.
    </p>

    <!-- Chart-Auswahl -->
    <ChartSelector
      :chart-types="chartTypes"
      v-model="selectedChart"
    />

    <!-- Anzeige des ausgewählten Charts -->
    <ChartTemplate>
      <component :is="selectedChart.component" />
    </ChartTemplate>

    <br>
    <h4>Was das Interesse an KI zeigt</h4>
    <p>
      Die Zeitreihen machen typische Dynamiken sichtbar. Kurze Ausschläge deuten darauf hin, dass viele Menschen in kurzer Zeit Orientierung suchen („Was ist…?“, „Wie nutze ich…?“), während flachere Phasen ein stabiles Grundrauschen an Neugier zeigen. Der Index ist relativ: Er bildet die Stärke von Veränderungen im gewählten Zeitraum ab, nicht absolute Nutzerzahlen. Ein einzelner Peak ohne dauerhaft erhöhte Grundlinie spricht eher für mediale Aufmerksamkeit; eine allmählich steigende Linie weist auf nachhaltiges Interesse hin. Für die Interpretation gilt daher: Kontext zählt; Ereignisse, Nachrichtenlage und Saisonalität beeinflussen das Bild.
    </p>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import ChartSelector from "@/components/ChartSelector.vue";
import ChartTemplate from "@/components/ChartTemplate.vue";
import LineChart from "@/components/LineChart.vue";
import MapChart from "~/components/MapChart.vue";

// Diagrammtypen
const chartTypes = [
  {
    key: "line",
    label: "Liniendiagramm",
    component: LineChart,
    buttonClass: "line-chart-button",
  },
  {
    key: "map",
    label: "Karte",
    component: MapChart,
    buttonClass: "line-chart-button",
  },
] as const;

// Standardauswahl Liniendiagramm
const selectedChart = ref<typeof chartTypes[number]>(chartTypes[0]);
</script>

<style>
.content-wrapper {
  margin: auto;
  padding: 2rem;
}

.content-title {
  font-size: 2rem;
  margin-bottom: 1rem;
}
</style>