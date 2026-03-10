# Waar leg jij de grens qua nette URLs ontwerpen?
De URLs op een website moeten **kort**, **duidelijk** en **logisch** opgebouwd zijn. Onnodige parameters horen weggelaten te worden en een nette URL bevat **geen** server-side script bestandsnamen.

> [WIKIPEDIA](https://en.wikipedia.org/wiki/Clean_URL): Clean URLs, by contrast, contain only the path of a resource, in a hierarchy that reflects some logical structure that users can easily interpret and manipulate.

> URL is ook een interface.

## Guessable
Gebruikers proberen vaak zelf de URL te raden. Daarom hoort de URL dan _guessable_ te zijn. 

* Als een gebruiker `/help` intypt terwijl de pagina eigenlijk `/support` heet, dan zou de website hem **automatisch** moeten **doorsturen**.


## Logische hiërarchie
en URL moet je stap voor stap kunnen inkorten.


## Geen bestandsextensies 
Een URL kan liever geen bestandnamen van server-side scripts bevatten om **3 redenen**:
1. Het maakt de URL langer.
2. De gebruiker moet weten wat voor scripts je gebruikt, voordat hij iets kan veranderen aan de URL.
3. Als de technologie op je site verandert, moet je ook de URL veranderen.


## Don't care about trailing slash
Een URL met een trailing slash hoort niet perse een error te geven of een andere pagina dan waar de gebruiker zich bevond.

* `example.com/about`

  `example.com/about/`

   * Dit zou dezelfde pagina moeten weergeven, doordat het 1 route in je server kiest en de ander ernaar redirect.


## Dezelfde URL patronen
Een URL zou zoveel mogelijk moeten lijken als URLs op andere websites. Bepaalde gebruikers zijn URLs gewend. als je deze anders zou maken, dan wordt het moeilijker te raden.


## Hetzelfde op elk apparaat
* Jane goes to your website on her iPhone and tweets a link to one of your pages. John clicks her link on his desktop computer. Should he see a mobile version of the website?


## Goede foutpagina
Als de gebruiker een typfout maakt in de URL kan je het beste gelijk een goede 404 pagina tonen. Met bijvoorbeeld een link naar de homepagina, zoekbalk of zoeken op woorden uit de URL.

### Voorbeeld:
<img width="625" height="503" alt="image" src="https://github.com/user-attachments/assets/8f7de0b4-6cd8-4309-8d15-97cf34758bfb" />


## Wat heeft het driestappenplan te maken met server-side rendering en callbacks?
De stappenplan kan je ook gebruiken bij het renderen. 
1. Je bedenkt eerst een URL waar je iets op wil laten zien. 
1. Als de gebruiker de URL bezoekt dan gaat er een HTTP request naar de server. 
1. Vervolgens als de gemaakte route bestaat, met behulp van `app.get` bijvoorbeeld, kan Express de bijbehorende callback functie uitvoeren.

In deze callback kun je vervolgens **server-side rendering** doen met `res.render()`. **De server genereert dan HTML en stuurt deze naar de browser**, zodat de gebruiker de pagina kan zien.

`Klik → event → functie`

`URL → request → callback → render`


## Welke van de drie manieren van routes aanmaken heb je al gebruikt?
string paths en route parameters.


## Wat zou je in jouw project nog anders dan HTML als response kunnen sturen?
1. De dynamische data van alle producten. 
2. Een error response sturen van een simpele gemaakte foutpagina.
3. Redirects maken bij formulieren met POST request, zodat de GET pagina wordt gerenderd na een refresh.


## Wat moet een goede 404 pagina volgens jou bevatten?
Een link naar de homepagina en zoekbalk.


## Welke bron ga je raadplegen om meer over regular expressions te leren?
[Route paths](https://expressjs.com/en/guide/routing.html#route-paths-based-on-regular-expressions)
[MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_expressions)