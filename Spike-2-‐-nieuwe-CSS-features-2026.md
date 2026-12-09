# Spike 2 – CSS features uit 2026

Voor deze spike heb ik drie CSS-features onderzocht die in 2026 Baseline zijn geworden
(bron: [modern-css.com baseline checker](https://modern-css.com/whats-new/baseline/)).
Ik heb ze gekozen omdat ik ze wil gebruiken in mijn concept: **Pretty abstract gradient tooltip**.

---

## 1. Anchor positioning

**Wat is het?**
Met anchor positioning koppel je een element (bijv. een tooltip) aan een ander element, met alleen CSS.

**Demo:**

**Belangrijkste code:**
```css
.knop {
  anchor-name: --mijn-knop;
}

.tooltip {
  position-anchor: --mijn-knop;
  position-area: top;
  position-try-fallbacks: flip-block;
}
```

**Vroeger:** JavaScript of een library zoals Popper / Floating UI.

**Wat ik leerde:**
Met `anchor-name` geef je de knop een naam, en met `position-anchor` zeg je tegen de tooltip waar hij bij hoort. Het leukste vond ik `position-try-fallbacks: flip-block`: toen ik de knop naar de bovenkant
van het scherm scrolde, sprong de tooltip vanzelf naar onder. Normaal moet je dat met JavaScript uitrekenen. Ik heb ook `position-area` veranderd van `top` naar `right` en `bottom` om te zien wat er gebeurt.

**Voor mijn concept:** de tooltip blijft aan de knop vastzitten en flipt als er geen ruimte is.

---

## 2. contrast-color()

**Wat is het?**
De browser kiest zelf zwarte of witte tekst die het best leesbaar is op een achtergrondkleur.

**Demo:**


**Belangrijkste code:**
```css
.vakjes li {
  background: var(--bg);
  color: contrast-color(var(--bg));
}
```

**Vroeger:** zelf per kleur de tekstkleur kiezen, of het contrast uitrekenen met JavaScript.

**Wat ik leerde:**
Ik heb gekleurde vakjes gemaakt en zelf kleuren toegevoegd, zoals crimson, lime en red. Met `contrast-color(var(--bg))` kiest de browser zelf zwarte of witte tekst. Wat me opviel: red kreeg zwarte tekst en crimson witte, terwijl ze op elkaar lijken. De browser kijkt dus naar hoe licht een kleur echt is. Met `@supports` kun je een fallback geven voor oudere browsers.

**Voor mijn concept:** tekst blijft leesbaar op tooltips met verschillende gradientkleuren.

---

## 3. shape()

**Wat is het?**
Met `shape()` teken je vormen voor `clip-path` met lijnen en curves, in procenten.
Daardoor schaalt de vorm mee met het element en kun je vormen soepel animeren.

**Demo's:**


**Belangrijkste code:**
```css
.pijl {
  clip-path: shape(
    from 0% 0%, line to 100% 0%, line to 100% 50%,
    line to 100% 100%, line to 0% 100%, line to 0% 50%, close
  );
  transition: clip-path .4s ease;
}

.pijl:hover {
  clip-path: shape(
    from 0% 0%, line to 85% 0%, line to 100% 50%,
    line to 85% 100%, line to 0% 100%, line to 10% 50%, close
  );
}
```

**Hoe ik een vorm bedenk:**
1. Vorm schetsen op papier in een vierkant
2. Bij elk hoekpunt de procenten uitproberen (x = naar rechts, y = naar beneden)
3. Met de klok mee omzetten naar `line to` en `curve to ... with ...`

**Vroeger:** `path()` met vaste pixels (schaalt niet mee) of een SVG.

**Wat ik leerde:**
Met `shape()`verbind je punten in procenten, dus de vorm schaalt mee met de knop. Om soepel te animeren moeten beide vormen evenveel punten hebben. Daarom heeft de rechthoek 6 punten in plaats van 4: de 2 extra punten worden bij hover de punt en de inkeping van de pijl.

**Voor mijn concept:** een tooltip in de vorm van een tekstballon, die soepel verandert bij openen.

---

## Reflectie
`shape()` vond ik het lastigst, omdat je goed moet opletten op de x- en y-as en de juiste procenten. Het hielp om de vorm te zien als een rondje met de klok mee, punt voor punt. Toch vond ik `shape()` ook het leukst en het meest praktisch, en ik ga het gebruiken in mijn concept.
