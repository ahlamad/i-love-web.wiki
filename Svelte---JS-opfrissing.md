# SvelteKit
## load() in +page.js of +page.server.js

Voordat de pagina gerenderet wordt met SvelteKit kan het eerst data ophalen via zo een functie in een bestand naast `+page.svelte`. De return-waarde van de functie is automatisch beschikbaar in je component via de data-prop. `+page.svelte` bestand is de parent van `+page.js` die een load functie exporteert. 

```html
const endpointBase = "https://fdnd.directus.app";
const cohortFilter = "filter[squads][squad_id][cohort][_eq]=2627";

export async function load() {
    const url = `${endpointBase}/items/person?${cohortFilter}`;
    const res = await fetch(url);
    const { data } = await res.json();
    const persons = data.map((person) => ({
        ...person,
        image: person.mugshot
            ? `${endpointBase}/assets/${person.mugshot}`
            : person.avatar ?? null,
    }));

    return { persons };
}
```

**DIT** is de enige plek waar je backend echt filtert. alle filtering die je verderop in `+page.svelte` ziet gebeurt **niet** op de server, maar in de browser op data die al binnen is. 

map() zorgt ervoor dat er een nieuwe array wordt gebouwt met een extra image-veld;  mugshot als die er is, anders avatar en anders gewoon null. [JAVASCRIPT ArrayPrototype map()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)

## Data ontvangen met $props
`$props()` is een **rune**. Met runes kan je in SvelteKit reactieve dingen aangeven in svelte-bestanden. Je geeft props aan een component door via attributen en aan de ontvangende kant vang je ze op met `$props()`. De inputs van een component heten **props**, kort voor **properties**. Je geeft props door zoals attributen op elementen; aan de ontvangende kant vang je props op met de $props rune, meestal door ze te destructureren.

```html
    let {cities, seasons = ['Lente', 'Zomer', 'Herfst', 'Winter']} = $props();
```

Hier destructureer ik twee props, waar seasons een fallback-waarde krijgt als de parent hem niet geeft. Destructuring laat je fallback-waarden declareren. die gebruikt worden als het component deze prop niet meekrijgt.

**Svelte leest je broncode voordat de app ooit draait, dat heet compileren en zoekt naar het patroon $props()**

#### Reactieve code
Reactieve code is code die zichzelf automatisch bijwerkt wanneer de data waarvan hij afhangt verandert, dus zonder dat jij hoeft te zeggen "update dit stukje nu opnieuw".