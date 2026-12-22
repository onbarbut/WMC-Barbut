# KM3-05 Flexbox: „Jetzt du!“

Name: Stefan Barbut (3CAIF)

Dateien: [`index.html`](index.html) · [`style.css`](style.css). Das HTML ist die Vorgabe aus Aufgabe KM3-05, Beispiel 1.
`height` und `position` kommen im CSS nicht vor.

---

## 1 · Vorhersage: welche Leiste entsteht?

```css
.leiste {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
}
.leiste .knopf { margin-left: auto; }
```

**Mit `margin-left: auto`:** Logo und Navigation stehen links nebeneinander
(nur 1rem `gap` dazwischen), der Button steht ganz rechts. Alle drei sind
senkrecht mittig (`align-items: center`).

**Warum:** Ein `auto`-Margin wird **vor** `justify-content` verteilt und frisst
den gesamten freien Platz der Leiste. Für `space-between` bleibt nichts mehr
übrig, deshalb hat es keine sichtbare Wirkung.

**Ohne die Zeile `margin-left`:** Jetzt verteilt `space-between` den freien
Platz. Das Logo steht links, der Button rechts, und die Navigation rutscht in
die **Mitte**, mit gleich großen Abständen links und rechts.

## 2 · Vorhersage: wie breit wird welche Karte?

Streifen 600 px, `gap: 15px`, drei Karten mit `flex: 1 1 90px`.

| Schritt | Rechnung |
|---|---|
| Platz für Karten | 600 − 2 × 15 = **570 px** |
| Summe der Basis | 3 × 90 = 270 px |
| freier Platz | 570 − 270 = **300 px** |
| Anteile (`flex-grow`) | 1 + 1 + 1 = 3 → 300 / 3 = 100 px pro Anteil |
| **Breite jeder Karte** | 90 + 100 = **190 px** |

**Mittlere Karte mit `flex: 2 1 90px`:**

| Schritt | Rechnung |
|---|---|
| Anteile | 1 + 2 + 1 = 4 → 300 / 4 = 75 px pro Anteil |
| äußere Karten | 90 + 75 = **165 px** |
| mittlere Karte | 90 + 2 × 75 = **240 px** |
| Kontrolle | 165 + 240 + 165 = 570 ✓ |

Die mittlere Karte ist also **nicht** doppelt so breit (240 statt 330). Verdoppelt
wird nur der Anteil am **freien Platz**, die Basis von 90 px bleibt gleich.

## 3 · Bauen: der Merch-Stand

| Teil | Umsetzung |
|---|---|
| a) Kopfleiste | `.leiste` mit `display: flex`, `align-items: center`, `gap: 1.5rem`. Die Navigation rutscht mit **`margin-left: auto`** an `.links` nach rechts, ohne `space-between`: Der automatische Rand nimmt sich den ganzen freien Platz links von der Navigation. |
| b) Hero | Bild `flex: 0 0 14rem` (bleibt genau 14rem), `aspect-ratio: 1` für quadratisch. Text `flex: 1 1 18rem` nimmt den Rest. `align-items: center` zentriert beides senkrecht. |
| c) Streifen | `flex-wrap: wrap` + `gap: 1rem`. Karten `flex: 1 1 14rem`. Gleich hoch durch den Standard `align-items: stretch`. Die Karte ist eine Spalte (`flex-direction: column`), der Preis klebt mit `margin-top: auto` unten. Das Badge steht über `justify-content: space-between` im `.karte-kopf` rechts. |
| d) Schmal | `@media (max-width: 700px)`: Kopfleiste `flex-wrap: wrap`, Hero `flex-direction: column`, Bild `aspect-ratio: 16 / 9`. Die Karten brauchen keine eigene Regel: Durch `flex-wrap` steht bei 400 px automatisch eine pro Zeile. |
| Extra (KM3-04) | `.karte:last-child { border: 2px dashed … }` umrahmt die letzte Karte anders, ohne neue Klasse im HTML. |

**Geprüft bei 400 px (DevTools-Gerätemodus):** Die Karten stehen untereinander,
es gibt keinen waagerechten Überlauf und keinen abgeschnittenen Text.

### e) Tabelle

| Anforderung | Meine Eigenschaft |
|---|---|
| Kinder bilden eine Leiste | `display: flex` |
| gleiche Abstände, nichts außen | `gap` |
| gleiche Höhe der Karten | `align-items: stretch` (Standard) |
| Karten wachsen gleichmäßig | `flex: 1 1 14rem` |
| Preis klebt unten in der Karte | Karte `flex-direction: column` + `margin-top: auto` am Preis |
| Badge steht rechts in der Karte | `justify-content: space-between` im `.karte-kopf` |
| Navigation rutscht nach rechts | `margin-left: auto` an `.links` |
| unter 700 px untereinander | `@media (max-width: 700px)` mit `flex-direction: column` |
