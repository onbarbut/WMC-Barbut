# KM3-06 CSS Grid: „Jetzt du!“

Name: Stefan Barbut (3CAIF)

Dateien: [`index.html`](index.html) · [`style.css`](style.css). Das HTML ist die Vorgabe aus Aufgabe KM3-06, Beispiel 1.
`position`, `float` und `height` kommen im CSS nicht vor.

---

## 1 · Vorhersage: welche Zellen deckt das Element?

Raster mit 4 Spalten und 3 Zeilen, das Kind hat `grid-column: 2 / 4; grid-row: 1 / 3;`.
Die Zahlen sind **Linien**, nicht Zellen: `2 / 4` geht von Linie 2 bis Linie 4,
also über die Spalten 2 und 3.

```
        Sp.1  Sp.2  Sp.3  Sp.4
Zeile 1 [  ] [XX]  [XX]  [  ]
Zeile 2 [  ] [XX]  [XX]  [  ]
Zeile 3 [  ] [  ]  [  ]  [  ]
```

→ Spalten 2–3, Zeilen 1–2 = **4 Zellen**.

**Geändert auf `grid-column: 2 / 5`** (Linie 2 bis Linie 5 = Spalten 2, 3, 4):

```
        Sp.1  Sp.2  Sp.3  Sp.4
Zeile 1 [  ] [XX]  [XX]  [XX]
Zeile 2 [  ] [XX]  [XX]  [XX]
Zeile 3 [  ] [  ]  [  ]  [  ]
```

→ Spalten 2–4, Zeilen 1–2 = **6 Zellen**. Das Element läuft jetzt bis zum
rechten Rand, gleich wie bei `grid-column: 2 / -1`.

## 2 · Vorhersage: wie viele Spalten entstehen?

`gap: 10px`, `repeat(auto-fit, minmax(150px, 1fr))`.
Bei *n* Spalten braucht man mindestens `n × 150 + (n − 1) × 10` px.

**Raster 700 px breit:**

| n | Mindestbreite | passt? |
|---|---|---|
| 4 | 4 × 150 + 3 × 10 = 630 px | ✓ |
| 5 | 5 × 150 + 4 × 10 = 790 px | ✗ |

→ **4 Spalten**. Breite jeder Spalte: (700 − 3 × 10) / 4 = 670 / 4 = **167,5 px**.

**Raster 500 px breit:**

| n | Mindestbreite | passt? |
|---|---|---|
| 3 | 3 × 150 + 2 × 10 = 470 px | ✓ |
| 4 | 630 px | ✗ |

→ **3 Spalten**. Breite jeder Spalte: (500 − 2 × 10) / 3 = 480 / 3 = **160 px**.

`1fr` verteilt den Rest gleichmäßig. Die Spalten werden also nie schmäler als
150 px, sondern wachsen über das Minimum hinaus, bis die Zeile voll ist.

## 3 · Bauen: die Termine-Seite

| Teil | Umsetzung |
|---|---|
| a) Gerüst | `.seite` mit `display: grid`, `grid-template-columns: 12rem 1fr`, `grid-template-rows: auto 1fr auto` und `grid-template-areas` (`"kopf kopf" / "plan termine" / "fuss fuss"`). Die Kinder bekommen ihren Bereich über `grid-area`. Dazu `gap: 1rem` und `min-height: 100dvh`, damit der Fuß unten sitzt. |
| b) Kartenraster | `.termine` mit `grid-template-columns: repeat(auto-fit, minmax(14rem, 1fr))`, `gap: 1rem`. **`align-content: start`** verhindert, dass die Kartenzeilen über die Höhe der `main`-Zelle verteilt werden: Die Karten beginnen oben. |
| c) Karteninhalt | Die Karte ist eine Flexbox-Spalte (`display: flex; flex-direction: column`). Der Preis klebt mit `margin-top: auto` unten (KM3-05). |
| d) Schmal | `@media (max-width: 720px)`: eine Spalte, Vorlage `"kopf" "plan" "termine" "fuss"`. Das HTML bleibt unverändert. |
| Extra (KM3-04) | `.karte:last-child { border: 2px dashed … }`: Die letzte Karte ist anders umrahmt, ohne neue Klasse. |

**Geprüft bei 400 px (DevTools-Gerätemodus):** Alle vier Bereiche stehen
untereinander, es gibt keinen waagerechten Überlauf.

### e) Tabelle

| Anforderung | Meine Eigenschaft |
|---|---|
| Container wird ein Raster | `display: grid` |
| zwei Spalten, links 12rem | `grid-template-columns: 12rem 1fr` |
| Bereiche im CSS zeichnen | `grid-template-areas` |
| Kopf über beide Spalten | `"kopf kopf"` in der Vorlage + `grid-area: kopf` |
| Abstand zwischen den Zellen | `gap: 1rem` |
| Fuß bleibt unten | `min-height: 100dvh` + `grid-template-rows: auto 1fr auto` |
| Spaltenzahl folgt der Breite | `repeat(auto-fit, minmax(14rem, 1fr))` |
| Karten beginnen oben | `align-content: start` |
| Preis klebt unten in der Karte | Karte `flex-direction: column` + `margin-top: auto` am Preis |
| unter 720 px alles untereinander | `@media (max-width: 720px)` mit `grid-template-columns: 1fr` und neuer Vorlage |
