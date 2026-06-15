<!--
Komponentenname: MapChart.vue
Interaktive Choroplethen-Karte der deutschen Bundesländer auf Basis von GeoJSON
und D3. Die Färbung (Sequenzverlauf) kodiert einen Interessen-/Indexwert pro
Bundesland für einen auswählbaren Zeitraum.
-->
<template>
  <div class="map-container">
    <h3>Interesse nach Bundesland</h3>
    <p>
      Die Karte macht regionale Unterschiede auf Bundesland-Ebene sichtbar. Jedes Land ist gemäß seines Indexwerts eingefärbt, von hell bei niedrigerem zu dunkel bei höherem relativen Interesse im gewählten Zeitraum. Beim Hovern erscheinen Bundesland und Wert als Tooltip, die Legende erläutert die Farbskala. Die Darstellung eignet sich, Muster und Schwerpunkte zu entdecken, etwa Ballungsräume oder Regionen mit starker Hochschul- und Tech-Präsenz. Zu beachten ist auch hier die relative Skalierung: Verglichen werden die Länder innerhalb des gewählten Zeitraums. Die Karte sagt nicht automatisch etwas über absolute Suchvolumina aus.
      <br><br>
    </p>

    <!-- Auswahl des sichtbaren Zeitraums -->
    <div class="controls">
      <h4 style="margin: auto 0 auto auto;">Zeitraum:</h4>
      <button
        v-for="p in periods"
        :key="p.key"
        class="control-button line-chart-button"
        :disabled="selectedPeriod === p.key"
        @click="changePeriod(p.key)"
      >
        {{ p.label }}
      </button>
    </div>

    <!-- Zeichenfläche für das D3-Kartendiagramm -->
    <div ref="containerRef" class="chart-container"></div>
  </div>
</template>

<script setup lang="ts">
import * as d3 from 'd3'
import { ref, onMounted, onBeforeUnmount, watch, nextTick } from 'vue'

// Farben des verlaufs
const mapInterpolator = d3.interpolateRgbBasis(["#E6FFFB", "#99F6E4", "#0EA5A6"]);

// Auswählbare Zeiträume (Label, CSV-Pfad)
type PeriodKey = '30d' | '90d' | '12m'
const periods = [
  { key: '30d' as const, label: '30 Tage',   file: '/data/interestByState_last30Days.csv' },
  { key: '90d' as const, label: '90 Tage',   file: '/data/interestByState_last90Days.csv' },
  { key: '12m' as const, label: '12 Monate', file: '/data/interestByState_last12Months.csv' },
]

const props = defineProps<{ width?: number; height?: number; geoUrl?: string }>() // Props zur Steuerung von Breite/Höhe und GeoJSON-Quelle
const width  = ref<number>(props.width  ?? 900) // Defaultbreite
const height = ref<number>(props.height ?? 980) // Defaulthöhe
const geoUrl = ref<string>(props.geoUrl ?? '/data/3_mittel.geo.json') // Dateipfad

const containerRef = ref<HTMLElement | null>(null) // Referenz auf das Container-Element
const selectedPeriod = ref<PeriodKey>('30d') // Aktuell ausgewählter Zeitraum

const valuesByState = ref<Map<string, number>>(new Map()) // Map normalisierter Bundesland-Name -> Wert

interface AnyFeature { type: 'Feature'; properties: Record<string, any>; geometry: any } // FeatureCollection der Bundesländer
const stateFeatures = ref<AnyFeature[]>([]) // GeoJSON-Features der Bundesländer

// Tooltip
let tooltip: d3.Selection<HTMLDivElement, unknown, HTMLElement, any> | null = null
/**
 * Erzeugt (einmalig) ein absolut positioniertes Tooltip-<div> am <body> und gibt die
 * D3-Selection darauf zurück. Bei erneutem Aufruf wird die bestehende Instanz genutzt.
 * @returns D3-Selection auf das Tooltip-Element
 */
function createTooltip() {
  if (tooltip) return tooltip
  tooltip = d3.select('body')
    .append('div')
    .attr('class', 'map-tooltip')
    .style('position', 'absolute')
    .style('pointer-events', 'none')
    .style('background', 'rgba(255,255,255,0.95)')
    .style('border', '1px solid #aaa')
    .style('border-radius', '4px')
    .style('padding', '6px 10px')
    .style('font-size', '13px')
    .style('color', '#222')
    .style('display', 'none')
  return tooltip
}

/**
 * Zeigt das Tooltip an einer Mausposition und befüllt es mit Bundesland und Wert.
 * @param name Vollständiger Bundeslandname für die Anzeige
 * @param value Numerischer Wert
 * @param event Maus-Event zur Positionierung
 */
function showTooltipPage(name: string, value: number | null, event: MouseEvent) {
  const t = createTooltip()
  t.style('display', 'block')
    .html(`<strong>Bundesland:</strong> ${name}<br><strong>Wert:</strong> ${formatValue(value)}`)
    .style('left', (event.pageX + 15) + 'px')
    .style('top', (event.pageY - 28) + 'px')
}

/**
 * Verschiebt den Tooltip relativ zur aktuellen Mausposition.
 * @param event Maus-Event (liefert pageX/pageY)
 */
function moveTooltip(event: MouseEvent) {
  if (!tooltip) return
  tooltip.style('left', (event.pageX + 15) + 'px')
         .style('top', (event.pageY - 28) + 'px')
}

/**
 * Verbirgt das Tooltip, wenn es existiert.
 */
function hideTooltip() {
  if (tooltip) tooltip.style('display', 'none')
}

// D3 Objekte
let svg: d3.Selection<SVGSVGElement, unknown, null, undefined> | null = null
let g: d3.Selection<SVGGElement, unknown, null, undefined> | null = null
let projection: d3.GeoProjection | null = null
let path: d3.GeoPath<any, d3.GeoPermissibleObjects> | null = null
let ro: ResizeObserver | null = null

/**
 * Aktualisiert den ausgewählten Zeitraum, falls er sich geändert hat.
 * @param key Zeitraum-Key ('30d' | '90d' | '12m')
 */
function changePeriod(periodKey: PeriodKey) {
  if (periodKey === selectedPeriod.value) return
  selectedPeriod.value = periodKey;
}

const TITLE = 'Künstliche Intelligenz'
/**
 * Wandelt einen CSV-Zahlenstring in eine Number um.
 * @param v Beliebiger CSV-Zelleninhalt
 * @returns Zahl oder null, falls nicht parsebar
 */
function parseCSVNumber(v: unknown): number | null {
  if (v == null) return null
  const num = Number(String(v).replace(/\./g, '').replace(',', '.'))
  return Number.isFinite(num) ? num : null
}

/**
 * Normalisiert einen Bundeslandnamen (Kleinschreibung, Umlaute -> ae/oe/ue/ss,
 * Entfernen von Sonderzeichen/Mehrfach-Leerzeichen) und mappt Synonyme auf eine kanonische Form.
 * @param name eingehender Name
 * @returns Normalisierte Schreibweise
 */
function normalizeStateName(name: string): string {
  const s = name
    .trim()
    .toLowerCase()
    .replace(/ä/g, 'ae').replace(/ö/g, 'oe').replace(/ü/g, 'ue').replace(/ß/g, 'ss')
    .replace(/[^a-z\s-]/g, '')
    .replace(/\s+/g, ' ')

  // Vereinheitlichungen
  const map: Record<string, string> = {
    'baden wuerttemberg': 'baden-wuerttemberg',
    'baden-wuerttemberg': 'baden-wuerttemberg',
    'baden-württemberg': 'baden-wuerttemberg',
    'mecklenburg vorpommern': 'mecklenburg-vorpommern',
    'nordrhein westfalen': 'nordrhein-westfalen',
    'rheinland pfalz': 'rheinland-pfalz',
    'thueringen': 'thueringen',
    'thuringen': 'thueringen',
  }
  const key = map[s] ?? s
  return key
}

/**
 * Gibt die korrekte (menschenlesbare) Schreibweise für einen normalisierten Bundeslandnamen zurück.
 * @param name normalisierte Form
 * @returns menschenlesbare Schreibweise
 */
function canonicalStateName(name: string): string {
  const key = normalizeStateName(name)
  const reverse: Record<string, string> = {
    'baden-wuerttemberg': 'Baden-Württemberg',
    'bayern': 'Bayern',
    'berlin': 'Berlin',
    'brandenburg': 'Brandenburg',
    'bremen': 'Bremen',
    'hamburg': 'Hamburg',
    'hessen': 'Hessen',
    'mecklenburg-vorpommern': 'Mecklenburg-Vorpommern',
    'niedersachsen': 'Niedersachsen',
    'nordrhein-westfalen': 'Nordrhein-Westfalen',
    'rheinland-pfalz': 'Rheinland-Pfalz',
    'saarland': 'Saarland',
    'sachsen': 'Sachsen',
    'sachsen-anhalt': 'Sachsen-Anhalt',
    'schleswig-holstein': 'Schleswig-Holstein',
    'thueringen': 'Thüringen',
  }
  return reverse[key] ?? name
}

/**
 * Formatiert einen numerischen Wert für die Anzeige im Tooltip.
 * @param v Wert
 * @returns Gerundeter Wert als String oder '-' bei fehlendem Wert
 */
function formatValue(v: number | null): string {
  if (v == null || !Number.isFinite(v)) return '-'
  return `${Math.round(v)}`
}

/**
 * Lädt die CSV für den aktuell gewählten Zeitraum und baut eine Map 'Bundesland -> Wert'.
 * Ist robust gegenüber variierenden Spaltennamen (nimmt 1. Spalte = Name, letzte Daten-Spalte = Wert).
 * @param file Pfad zur CSV-Datei
 */
async function loadValuesFromCSV(file: string) {
  const rows = (await d3.csv(file)) as unknown as Array<Record<string, string>> & { columns: string[] }
  const cols: string[] = (rows as any).columns?.filter(Boolean) ?? []
  const nameCol: string = cols[0] ?? 'Region'
  const valueCol: string = cols[1] ?? cols[cols.length - 1] ?? TITLE

  const m = new Map<string, number>()
  for (const r of rows) {
    const rawName = String(r[nameCol] ?? '').trim()
    const num = parseCSVNumber(r[valueCol])
    if (!rawName || num == null) continue
    m.set(normalizeStateName(rawName), num)
  }
  valuesByState.value = m
}

/**
 * Lädt GeoJSON und stellt sicher, dass Bundesland-Features vorliegen.
 */
async function loadStateFeatures() {
  const raw: any = await d3.json(geoUrl.value)
  const feats: AnyFeature[] = Array.isArray(raw?.features) ? raw.features : []

  // Prüfen, ob explizite Bundesländer vorhanden sind
  const explicitStates = feats.filter(f => {
    const p = f.properties || {}
    const t = String(p.type ?? p.TYPE ?? '').toLowerCase()
    const hasStateFlag = t === 'state' || t === 'bundesland'
    const hasStateName = !!(p.name || p.NAME_1)
    return hasStateFlag && hasStateName
  })

  if (explicitStates.length) {
    stateFeatures.value = explicitStates.map(f => ({
      type: 'Feature',
      properties: { NAME_1: canonicalStateName(String(f.properties.name ?? f.properties.NAME_1 ?? '')) },
      geometry: f.geometry,
    }))
    return
  }
}

/**
 * Ermittelt eine sinnvolle Größe für das SVG basierend auf dem Container-BoundingClientRect.
 * @returns Objekt mit Breite und Höhe
 */
function getContainerSize() {
  const el = containerRef.value
  if (!el) return { w: width.value, h: height.value }
  const rect = el.getBoundingClientRect()
  const w = Math.max(320, rect.width)
  const h = Math.max(360, Math.min(rect.width * 1.05, height.value))
  return { w, h }
}

/**
 * Zeichnet Bundesländer im Container und baut eine Legende inkl. Achse.
 */
function render() {
  if (!containerRef.value) return

  // Leert den Container, damit ein frisches SVG gezeichnet werden kann
  d3.select(containerRef.value).selectAll('*').remove()

  const { w, h } = getContainerSize()

  svg = d3.select(containerRef.value)
    .append('svg')
    .attr('viewBox', `0 0 ${w} ${h}`)
    .attr('width', w)
    .attr('height', h)

  g = svg.append('g')

  const PAD_GAP = 30;       // Abstand zwischen Karte und Legende
  const PAD_LEGEND_H = 10;  // Höhe der Legendenleiste
  const PAD_AXIS_H = 16;    // Platz für Achsen-/Tick-Labels unter der Leiste
  const bottomPad = PAD_GAP + PAD_LEGEND_H + PAD_AXIS_H;

  // Projection
  const fc: any = {
    type: 'FeatureCollection',
    features: stateFeatures.value as any,
  }
  projection = d3.geoMercator().fitExtent([[0, 0], [w, h - bottomPad]], fc)
  path = d3.geoPath(projection)

  // Wertebereich aus CSV bestimmen und auf 0..100 begrenzen
  const vals = Array.from(valuesByState.value.values()).filter(v => Number.isFinite(v)) as number[]
  const vmin = Math.min(...vals, 0)
  const vmax = Math.max(...vals, 100)
  const color = d3.scaleSequential(mapInterpolator).domain([vmin, vmax]).clamp(true);

  // Pfade je Bundesland zeichnen und nach Wert einfärben und Tooltip-Events registrieren
  g.selectAll('path.state')
    .data(stateFeatures.value)
    .enter()
    .append('path')
    .attr('class', 'state')
    .attr('d', d => path!(d as any)!)
    .attr('fill', d => {
      const name = canonicalStateName(String((d.properties?.NAME_1 ?? d.properties?.name) || ''))
      const v = valuesByState.value.get(normalizeStateName(name))
       return Number.isFinite(v as number) ? color(v as number) : "#eee";
    })
    .attr('stroke', '#ffffff')
    .attr('stroke-width', 0.75)
    .on('mouseover', function (event: MouseEvent, d: any) {
      const name = canonicalStateName(String((d.properties?.NAME_1 ?? d.properties?.name) || ''))
      const v = valuesByState.value.get(normalizeStateName(name)) ?? null
      d3.select(this).attr('stroke', '#333').attr('stroke-width', 1)
      showTooltipPage(name, v, event)
    })
    .on('mousemove', function (event: MouseEvent) {
      moveTooltip(event)
    })
    .on('mouseout', function () {
      d3.select(this).attr('stroke', '#ffffff').attr('stroke-width', 0.75)
      hideTooltip()
    })

  // Legende: linearer Farbverlauf und einfache Achse zur Orientierung
  const legendW = Math.min(280, w - 24)
  const legendH = 10
  const legendX = 12
  const legendY = h - bottomPad + PAD_GAP

  const defs = svg.append('defs')
  const grad = defs.append('linearGradient')
    .attr('id', 'gm-grad')
    .attr('x1', '0%').attr('x2', '100%')
    .attr('y1', '0%').attr('y2', '0%')
    .style('margin-top', '50px')

  for (let i = 0; i <= 10; i++) {
    grad.append("stop")
    .attr("offset", `${i * 10}%`)
    .attr("stop-color", mapInterpolator(i / 10))
  }

  svg.append('rect')
    .attr('x', legendX)
    .attr('y', legendY)
    .attr('width', legendW)
    .attr('height', legendH)
    .attr('fill', 'url(#gm-grad)')
    .attr('rx', 2)

  const axisScale = d3.scaleLinear().domain([vmin, vmax || 100]).range([legendX, legendX + legendW])
  const axis = d3.axisBottom(axisScale).ticks(5).tickSize(4)
  svg.append('g')
    .attr('transform', `translate(0, ${legendY + legendH})`)
    .call(axis as any)
    .selectAll('text')
    .attr('font-size', 10)
}

/**
 * Komplett-Refresh: CSV und GeoJSON laden, dann rendern.
 * Wird initial und bei Zeitraumwechsel aufgerufen.
 */
async function refresh() {
  await loadValuesFromCSV(periods.find(p => p.key === selectedPeriod.value)!.file)
  await loadStateFeatures()
  await nextTick()
  render()
}

/**
 * Initialisiert Tooltip und ResizeObserver und triggert den ersten Render.
 */
onMounted(async () => {
  createTooltip()
  ro = new ResizeObserver(() => render())
  if (containerRef.value) ro.observe(containerRef.value)
  await refresh()
})

// Aufräumen (Beobachter abmelden und Tooltip-Element entfernen)
onBeforeUnmount(() => { ro?.disconnect(); tooltip?.remove(); tooltip = null })

// Neu laden der CSV und neues rendern bei Wechsel des Zeitraums
watch(selectedPeriod, async () => { await refresh() })
</script>

<style scoped>
.map-container {
  max-width: 1000px;
  margin: 0 auto;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 6px 18px rgba(0,0,0,.06);
  padding: 1rem;
  position: relative;
}
</style>