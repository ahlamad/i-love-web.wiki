Daily check-out:

### Schrijf drie dingen op die je vandaag hebt geleerd over CSS
1. Custom properties, oftewel variabelen.
1. Hoe je een stylesheet maakt in CSS.
1. Hoe Cascade werkt met de specifity


### Voeg links toe aan je Learning Journal met interessante voorbeelden en bronnen uit de slides, workshop en CSS quiz

<img width="688" height="429" alt="image" src="https://github.com/user-attachments/assets/a767ae6d-708e-421b-8f18-42cbe8533382" />
https://codepen.io/shooft/pen/wBGajQZ
[Dark Mode in CSS](https://css-tricks.com/dark-modes-with-css/)
[Using CSS custom properties (variables)](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)

### Schrijf op in welke nieuwe CSS feature jij je komende tijd wil gaan verdiepen

:nth-of-type() — More Control Over Selection

Building on nth-child(), nth-of-type() allows selecting elements based on type, providing finer control over styles.

/* Style every 2nd paragraph inside an article */
article p:nth-of-type(2n) {
  color: darkgray;


***

:is() and :where() — Simplifying Complex Selectors

These pseudo-classes make complex CSS selectors more readable and maintainable.

:is(h1, h2, h3) {
  font-family: 'Inter', sans-serif;
}

Use Cases:
Reduce redundancy in selectors.
Apply global styling efficiently.
Improve maintainability of large codebases.


https://medium.com/@ignatovich.dm/css-in-2025-new-selectors-container-queries-and-ai-generated-styles-3ebf705f880f