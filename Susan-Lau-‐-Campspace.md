# API & DATA STORE

## Where do i get my data from?
### Array
Data wordt opgeslagen inde applicatie d.m.v array structuur.

* Tijdelijke opslag 
* Geschikt voor kleine datasets
* Vaak gebruikt voor testing of prototypes

### Database
Data wordt opgeslagen in de database, SQL etc.

* Permanente opslag
* Voor grote datasets
* Ondersteunt relaties en transacties

### JSON; api elasticsearch
Data vanuit een API fetchen en ontvangen via JSON structuur.

* Frontend- en backendcommuniatie
* Communicatie via JSON

> Elasticsearch is een open-source, gedistribueerd zoek- en analyseplatform ontwikkeld door Elastic. Het is gebouwd op de Apache Lucene-bibliotheek en ontworpen om enorme hoeveelheden gestructureerde, ongestructureerde en vectorgegevens in bijna realtime te indexeren, doorzoeken en analyseren.
(in json document taal)

## Filter of Campspace
Op de pagina van _[Campspace](https://campspace.com/nl)_ kan je als gebruiker **filteren** voor een ideale kampeerplek. De filter lijkt een `formulier` te zijn met `checkboxen` waarvan je meerdere aan kunt klikken. Rechtsonder vindt je de `knop` die de passende resultaten laat zien.

<img align="center" width="433" height="271" alt="image" src="https://github.com/user-attachments/assets/bba69864-8ab7-4f6f-9e37-d8c29e1e7f57" />
<img align="center" width="688" height="541" alt="image" src="https://github.com/user-attachments/assets/b9148700-c388-4a3b-89dd-9fcb2690c961" />

[Link naar website met filter formulier](https://campspace.com/nl/campings?placeId=&location=&startDate=&endDate=&numberOfAdults=1&numberOfChildren=0&filter%5Baccommodations%5D%5B%5D=bring_tent&filter%5Baccommodations%5D%5B%5D=bring_tent&filter%5Bamenities%5D%5B%5D=hot_shower&filter%5Bamenities%5D%5B%5D=phone_charging&filter%5Bamenities%5D%5B%5D=rv_sanitation)

## Pagination/Paginering
### 

pagnination via pagina's

> **In makkelijke taal: grote lijst opdelen in kleine pagina’s zodat alles sneller en overzichtelijker blijft.**


alle elementen zien uit de list je wilt minder tonen en missen feedback geven over hoeveel pagina's etc er zijn
filter knop laat ook zien hoeveelfilters aanzzijn

Loops & if statements