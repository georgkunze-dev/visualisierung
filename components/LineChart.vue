<!--
Komponentenname: LineChart
Interaktives Liniendiagramm zur Darstellung des Suchinteresses an „Künstliche Intelligenz“.
Die Daten werden periodisch (30/90 Tage, 12 Monate) aus CSV-Dateien geladen und mit D3 gerendert.
Beim Wechsel des Zeitraums wird ein sanfter Crossfade eingesetzt.
-->
<template>
  <div class="chart-wrapper">
    <h3>Interesse an KI</h3>
    <p>
      Das Liniendiagramm zeigt, wie sich das Suchinteresse an „Künstliche Intelligenz“ im ausgewählten Zeitraum
      entwickelt. Auf der X-Achse steht das Datum, auf der Y-Achse der Indexwert zwischen 0 und 100. Über die
      Zeitraum-Auswahl lässt sich der Ausschnitt wechseln. Beim Überfahren einzelner Punkte erscheinen Datum und Wert
      als Tooltip. So werden Trends, Wendepunkte und die Stärke von Ausschlägen sichtbar und es lässt sich gut erkennen,
      ob ein Peak nachhaltig wirkt oder schnell verpufft.
      <br><br>
    </p>

    <!-- Auswahl des sichtbaren Zeitraums -->
    <div class="controls">
      <h4 style="margin: auto 0 auto auto;">Zeitraum:</h4>
      <button v-for="p in periods" :key="p.key" class="control-button line-chart-button"
        :disabled="selectedPeriod === p.key" @click="changePeriod(p.key as PeriodKey)">
        {{ p.label }}
      </button>
    </div>

    <!-- Zeichenfläche für das D3-Liniendiagramm -->
    <div ref="chartContainer" class="chart-container"></div>

    <!-- Ladeanzeige, solange keine Daten vorhanden sind -->
    <p v-if="!data.length" style="text-align:center; margin: .5rem 0 0;">Daten werden geaden ...</p>
  </div>
</template>

<script setup lang="ts">
import * as d3 from "d3";
import { ref, watch, onMounted, onBeforeUnmount } from "vue";

type PeriodKey = "30d" | "90d" | "12m";
type DataRow = { date: Date; value: number };
type Period = {
  key: PeriodKey;
  label: string;
  file: string;
  dateCol: "Tag" | "Woche";
};

// Spaltenname der Zielmetrik im CSV (Y-Wert)
const valueColumn = "Künstliche Intelligenz: (Deutschland)";

// Auswählbare Zeiträume (Label, CSV-Pfad, Datums-Spalte)
const periods: ReadonlyArray<Period> = [
  { key: "30d", label: "30 Tage", file: "/data/intersestByPeriod_last30Days.csv", dateCol: "Tag" },
  { key: "90d", label: "90 Tage", file: "/data/intersestByPeriod_last90Days.csv", dateCol: "Tag" },
  { key: "12m", label: "12 Monate", file: "/data/intersestByPeriod_last12Months.csv", dateCol: "Woche" },
] as const;

const chartContainer = ref<HTMLDivElement | null>(null); // Referenz auf das Container-Element
const selectedPeriod = ref<PeriodKey>("30d"); // Aktuell ausgewählter Zeitraum
const data = ref<DataRow[]>([]); // Diagrammdaten

const parseDate = d3.timeParse("%Y-%m-%d"); // Parser für ISO-Datumsstrings (YYYY-MM-DD)
const fmtValue = d3.format(",.0f"); // Formatierer für Zahlenwerte
const fmtDate = d3.timeFormat("%d.%m.%Y"); // Formatierer für Datumswerte

/**
 * Setzt den ausgewählten Zeitraum.
 */
function changePeriod(periodKey: PeriodKey) {
  if (periodKey === selectedPeriod.value) return
  selectedPeriod.value = periodKey;
}

/**
 * Lädt die CSV-Datei für den gegebenen Zeitraum, parst Datum und Wert
 * und schreibt ein bereinigtes, sortiertes Array nach „data“.
 *
 * @param periodKey - Schlüssel des Zeitraums ("30d" | "90d" | "12m")
 */
async function loadCsv(periodKey: PeriodKey) {
  const period = periods.find(p => p.key === periodKey);
  if (!period) return;

  let raw: d3.DSVRowArray<string>;
  try {
    raw = await d3.csv(period.file);
  } catch (e) {
    console.error("CSV load error:", e);
    data.value = [];
    return;
  }

  const parsed = raw
    .map((row: any) => {
      const dateStr = String(row[period.dateCol] ?? "").trim();
      const date = parseDate(dateStr) as Date | null;
      // Ersetzt Kommas durch Punkte, um CSV-Formatierungen in Zahlen zu konvertieren
      const value = Number(String(row[valueColumn] ?? "").replace(",", "."));
      return { date, value };
    })
    .filter(d => d.date instanceof Date && !isNaN(+d.date) && Number.isFinite(d.value))
    .sort((a, b) => +a.date! - +b.date!) as DataRow[];

  data.value = parsed;
}

/**
 * Zeichnet das Liniendiagramm in den Container
 */
function renderChart() {
  if (!chartContainer.value) return;

  // Leert den Container, damit ein frisches SVG gezeichnet werden kann
  chartContainer.value.innerHTML = "";
  if (!data.value.length) return;

  const margin = { top: 20, right: 20, bottom: 40, left: 50 };
  const width = chartContainer.value.clientWidth - margin.left - margin.right;
  const height = 300 - margin.top - margin.bottom;

  // Neues SVG im Container erzeugen
  const svg = d3
    .select(chartContainer.value)
    .append("svg")
    .attr("width", width + margin.left + margin.right)
    .attr("height", height + margin.top + margin.bottom);

  const g = svg.append("g").attr("transform", `translate(${margin.left},${margin.top})`);

  // Skalen
  const x = d3
    .scaleTime()
    .domain(d3.extent(data.value, d => d.date) as [Date, Date])
    .range([0, width]);

  const y = d3
    .scaleLinear()
    .domain([0, d3.max(data.value, d => d.value)!])
    .nice()
    .range([height, 0]);

  // Tick-Format und Achsengenerator
  // Beschriftung der X-Achse abhängig vom Zeitraum (Monat/Jahr vs. Tag/Monat)
  const xTickFormat =
  selectedPeriod.value === "12m"
    ? d3.timeFormat("%b %Y")
    : d3.timeFormat("%d.%m");

  const numTicks = 6;
  const tickVals = x.ticks(numTicks);

  // Vertikale Gridlines an den aktuellen Achsen-Ticks
  g.append("g")
  .attr("class", "grid x-grid")
  .attr("transform", `translate(0,${height})`)
  .call(
    d3.axisBottom(x)
      .tickValues(tickVals)
      .tickSize(-height)
      .tickFormat(() => "")
  )
  .call(gr => gr.select(".domain").remove())
  .call(gr => gr.selectAll(".tick line").attr("shape-rendering", "crispEdges"))
  .lower();

  // Achsen zeichnen
  g.append("g")
    .attr("class", "x-axis")
    .attr("transform", `translate(0,${height})`)
    .call(d3.axisBottom(x).tickValues(tickVals).tickFormat(xTickFormat as any));

  g.append("g")
    .attr("class", "y-axis")
    .call(d3.axisLeft(y));

  // Linie
  const line = d3
    .line<DataRow>()
    .defined(d => d.date instanceof Date && !isNaN(+d.date) && Number.isFinite(d.value)) // Filterung fehlerhafter Datenpunkte
    .x(d => x(d.date))
    .y(d => y(d.value));

  g.append("path")
    .datum(data.value)
    .attr("class", "line-path")
    .attr("fill", "none")
    .attr("stroke", "#2563EB")
    .attr("stroke-width", 2)
    .attr("d", line);

  // Tooltip
  const tooltip = d3.select(chartContainer.value)
    .append("div")
    .attr("class", ".chart-tooltip")
    .style("position", "absolute")
    .style('background', 'rgba(255,255,255,0.95)')
    .style('border', '1px solid #aaa')
    .style('border-radius', '4px')
    .style('padding', '6px 10px')
    .style('font-size', '13px')
    .style('color', '#222')
    .style("opacity", 0)
    .style("pointer-events", "none");

  // Punkte und Hoververhalten
  g.selectAll(".data-point")
    .data(data.value)
    .enter()
    .append("circle")
    .attr("class", "data-point")
    .attr("cx", d => x(d.date))
    .attr("cy", d => y(d.value))
    .attr("r", 4)
    .attr("fill", "#2563EB")
    .on("mouseenter", function (event: MouseEvent, d: DataRow) {
      d3.select(this).attr("r", 6);
      tooltip
        .style("opacity", 1)
        .html(`Datum: ${fmtDate(d.date)}<br/>Wert: ${fmtValue(d.value)}`)
        .style("left", `${x(d.date) + margin.left}px`)
        .style("top", `${y(d.value) + margin.top - 10}px`);
    })
    .on("mousemove", function (event: MouseEvent, d: DataRow) {
      tooltip
        .style("left", `${x(d.date) + margin.left}px`)
        .style("top", `${y(d.value) + margin.top - 10}px`);
    })
    .on("mouseleave", function () {
      d3.select(this).attr("r", 4);
      tooltip.style("opacity", 0);
    });
}

/**
 * Sanfter Zeitraumwechsel (Crossfade):
 * Klont das vorherige SVG, zeichnet das neue und blendet zwischen beiden über.
 */
function renderChartCrossfade(): void {
  const container = chartContainer.value;
  if (!container) return;

  const prev = container.querySelector("svg");
  let prevClone: SVGSVGElement | null = null;
  if (prev) prevClone = prev.cloneNode(true) as SVGSVGElement;

  renderChart();

  const next = container.querySelector("svg") as SVGSVGElement | null;
  if (!next) return;

  // Hilfsfunktion, stellt ein SVG absolut über dem Container, um Überblendung zu ermöglichen
  const overlay = (el: SVGSVGElement | null) => {
    if (!el) return;
    d3.select(el)
      .style("position", "absolute")
      .style("left", "0")
      .style("top", "0")
      .style("right", "0")
      .style("bottom", "0");
  };
  overlay(next);

  if (prevClone) {
    overlay(prevClone);
    container.insertBefore(prevClone, next);

    d3.select(next)
      .style("opacity", 0)
      .transition(d3.transition().duration(250).ease(d3.easeCubicOut))
      .style("opacity", 1);

    d3.select(prevClone)
      .transition(d3.transition().duration(250).ease(d3.easeCubicOut))
      .style("opacity", 0)
      .on("end", () => prevClone && prevClone.remove());
  }
}

// Resize-Handling
let ro: ResizeObserver | null = null;

onMounted(async () => {
  await loadCsv(selectedPeriod.value);
  renderChartCrossfade();

  if (chartContainer.value) {
    // Neu initialisieren bei Größenänderung mit Crossfade
    ro = new ResizeObserver(() => renderChartCrossfade());
    ro.observe(chartContainer.value);
  }
});

// Aufräumen bei Komponenten-Demontage
onBeforeUnmount(() => {
  if (ro && chartContainer.value) ro.unobserve(chartContainer.value);
  ro = null;
});

// Neu laden der CSV und neues rendern bei Wechsel des Zeitraums
watch(selectedPeriod, async (p) => {
  await loadCsv(p);
  renderChartCrossfade();
});
</script>

<style>
@import "@/assets/styles/chart-styles.css";
@import "@/assets/styles/d3-element-styles.css";

.chart-container {
  position: relative;
}
</style>