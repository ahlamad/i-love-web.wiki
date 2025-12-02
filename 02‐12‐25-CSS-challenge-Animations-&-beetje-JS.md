### Animatie anatomie
1. HTML-element bepalen dat gaat animeren. Je kiest een element als het ware.
1. Animatie defiëneren. Dat doe je met `@keyframes {}`
1. Animatie aan status van element koppelen. Door middel van `animation-name:`.
1. Duur van animatie bepalen. Door middel van `animation-duration:`.

### Andere properties voor animaties:
1. `animation-delay:`, numbers.
1. `animation-direction:`, reverse/alternate
1. `animation-iteration-count:`, numbers/infinite
1. `animation-play-state:`, paused/running.
1. `animation-timing-function:`, linear/ease-in/ease-in-out/ease-out

### Keyframe graphs
Zijn soortvan schetsen om **structuur te bepalen hoe je de keyframe gaat gebruiken**. Hieronder 2 voorbeelden. De eerste is voor een makkelijke animatie wat uit het hoofd kon en de tweede voor een wat ingewikkeldere waar een keyframe graph bij kan helpen.

<img width="900" height="623" alt="image" src="https://github.com/user-attachments/assets/06520302-af95-4252-9580-e6462d4292b8" />

<img width="900" height="612" alt="image" src="https://github.com/user-attachments/assets/0cc61585-3af9-4a16-847d-a83d59ac204a" />


Animation JS
1. Class toevoegen aan het HTML-element wat jij gekozen hebt. Bijvoorbeeld: de button.
> Daarmee trigger je de CSS.
2. De variabele defiëneren door te zoeken naar het juiste HTML-element **met**:

**document.querySelector('_html-element waar jij iets mee wilt doen_')**

3. Aangeven naar welke actie de JS moet luisteren **met**:

**_html-element waar JS naar moet luisteren_.addEventListener('click',  _functienaam die je hierna maakt_);**

> dus het element uit de html gaat de functie uitvoeren als er gedrukt wordt op het element.


4. Functie maken met een naam naar keuze > om aan het gekozen HTML-element een class toe te voegen **met**: 

**_html-element waar jij iets mee wilt doen_.classList.add('_classnaam die je wilt toevoegen en die genaamd hebt in de CSS in stap 1_')**
> de classnaam wordt toegevoegd aan het html element en voert de functie uit met de css.

* add
* remove
* toggle

* click
* dblclick
 
### Transform origin
![Image (17)](https://github.com/user-attachments/assets/52c6880c-ba5c-4107-bc91-301d643259d3)


### Bronnen:
[Animation properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation)

[prefers-reduced-motion voor vermindering van animaties](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion)

[Wanneer een animatie klaar is en die geeft dat door aan JS](https://developer.mozilla.org/en-US/docs/Web/API/Element/animationend_event)