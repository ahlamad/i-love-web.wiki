### Beantwoord deze vragen over de Code/Design Review in je Learning Journal:
1. Maak je genoeg gebruik van de gezamenlijke stylesheet?

   _Ik mag meer gebruik maken van de classes voor formulier-elementen uit de stylesheet._

***

2. Benoem twee voorbeelden hoe je gebruik maakt van de cascade.

   1. Hieronder zie je hoe ik geneste selectors gebruik binnen de class `header-bar`, geneste selectors maken stijlen specifieker en overschrijven de stijlen uit de stylesheet:
https://github.com/ahlamad/look-and-feel-corporate-identity/blob/66529bd82e4ad3cd1790c1fc945a7f1c7411ab99/notifications.css#L28-L57


   1. Hier probeer ik zo specifiek mogelijk een bepaalde svg en zijn kinderen aan te spreken in de section door pseudoclasses te gebruiken:
https://github.com/ahlamad/look-and-feel-corporate-identity/blob/66529bd82e4ad3cd1790c1fc945a7f1c7411ab99/notifications.css#L68-L81

***

3. Schrijf drie custom properties op die je gebruikt in je eigen repo vanuit de gezamenlijke stylesheet.

   _1. background-color: var(--primary-color);_

   _2. font-size: var(--second-line);_

   _3. color: var(--white);_

***

4. Heb je door de code/design review verbeterpunten gevonden voor de gezamenlijke stylesheet? Welke issues zijn er op de gezamenlijke repo ingeschoten (op basis van jouw werk)?

   Betere classnamen bedenken voor de navigatie en foor de feedback-bar. En schaduwen properties bedenken.