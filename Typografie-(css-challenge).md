## Wat heb je geleerd? Wat vindt je belangrijk om te onthouden?

https://github.com/fdnd-task/css-challenges/blob/main/docs/pres/FDND-CSSchallenge7-Fonts-intro.pdf


### Hoe je een `font-family` kan laten inladen door @font-face.

1. font-weight begint vanaf 100 (heel dun) en gaat tot 900 (heel vetgedrukt). De default is normaal (400).<img width="150" height="300" alt="image" src="https://github.com/user-attachments/assets/130d16a0-9b16-4164-a7cb-a65abe91db73" />


1. font-style zorgt ervoor dat e de tekst schuin gedrukt kan maken door de eigenschap `italic` te gebruiken.

[@font-face Rule](https://www.w3schools.com/cssref/atrule_font-face.php)


***


Met de tool [font-squirrel](https://www.fontsquirrel.com/tools/webfont-generator) kun je je font omzetten naar de verschillende font-types die je nodig hebt. En passant wordt de CSS die je nodig hebt ook voor je gegenereerd.

1. De fonts zet je in je font-mapje.
2. In je CSS neem je @font-face code op zodat de fonts naar de computer van de gebruiker gedownload worden.
3. Daarna kun je de fonts gebruiken


***


**font-display: fallback**

_Acts as a compromise between the auto and swap values. The browser will hide the text for about 100ms and, if the font has not yet been downloaded, will use the fallback text. It will swap to the new font after it is downloaded, but only during a short swap period (probably 3 seconds)._
[font-display](https://css-tricks.com/almanac/properties/f/font-display/)

### Best Web Safe Fonts for HTML and CSS:

Web safe fonts is een verzameling fonts die standaard op bijna alle besturingssystemen geïnstalleerd wordt. 
* Arial (sans-serif)
* Verdana (sans-serif)
* Tahoma (sans-serif)
* Trebuchet MS (sans-serif)
* Times New Roman (serif)
* Georgia (serif)
* Garamond (serif)
* Courier New (monospace)
* Brush Script MT (cursive)


### CSS place-content property

The place-content property is used in flexbox and grid layouts, and is a shorthand property for the following properties:

1. [align-content](https://www.w3schools.com/cssref/css3_pr_align-content.php)
1. [justify-content](https://www.w3schools.com/cssref/css3_pr_justify-content.php)

If the place-content property has two values:

`place-content: start center;`

**align-content** property value is '**start**'

**justify-content** property value is '**center**'

***

If the place-content property has one value:

`place-content: end;`

**align-content** and **justify-content** property values are both '**end**'


### CSS linear-gradient() function

`  background-image: linear-gradient(`
    `-10deg,`
    `var(--rood) 50%,`
    `var(--wit) 0`
    `); `

https://www.w3schools.com/cssref/tryit.php?filename=trycss3_gradient-linear_angles
