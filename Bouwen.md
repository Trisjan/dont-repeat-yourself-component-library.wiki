Bij het bouwen van ons product voor de opdrachtgever hebben wij ons oude project geimplementeerd naar deze repo en zijn hier onze pagina's gaan ombouwen naar componenten in de vorm van atoms molecules en organisms. Dit maakt de code zeer bruikbaar en makkelijk vindbaar/herbruikbaar.

# Mappenstructuur ombouw
Bij het ombouwen van onze project hebben we als eerst de mappenstructuur aangepast. Hierbij hebben we een aantal mappen aangemaakt in de lib folder.

## Oud
Hier is te zien hoe onze oude mappenstructuur eruit zag. Deze was puur gemaakt uit een paar mappen in de route folder en voor de rest was er niks bijzonders (in de lib folder) op de utils map na.

![image](https://github.com/Trisjan/dont-repeat-yourself-component-library/assets/74552944/c924dd38-4363-4e11-8953-84a76c233c75)

## Nieuw
Hieronder is onze nieuwe mappenstructuur te zien. Deze mappenstructuur geeft een beter overzicht van wat er gemaakt word en maak het ook makkelijker om aanpassingen te maken op een button die over de hele site gebruikt wordt.

![image](https://github.com/Trisjan/dont-repeat-yourself-component-library/assets/74552944/f1a6ba40-0db7-4ff8-97fa-6d81ae176d77)


# Uitleningen en Verlengen pagina (Trisjan)
Ik (Trisjan) heb gebouwd aan de uitleningen en verlengingen pagina. Deze pagina bestaat (momenteel) uit 2 molecules en 2 atoms.

## Molecules en Atoms
Op de uitleningen en verlengen pagina had ik origineel een carrousel en tabel staan. Dit waren 2 componenten maar nadat we in week 2 van sprint 16 les kregen over atoms molecules en organisms moest ik deze weer opsplitsen in kleinere componenten zodat de site nog beter beheerbaar is en de code makkelijk te vinden is met deze structuur.

### Carrousel (Officieel een organism)
Voor de carrousel wilde ik een organism maken die bestond uit molecules maar omdat ik mijn carrousel dynamisch wilde maken is dit mij nog niet gelukt. Als oplossing hiervoor heb ik momenteel van de cards een molecule gemaakt en hierdoor heen geloopt in de page.svelte.

Ik heb dus voor nu de carrousel gemaakt in de page svelte met een loop door de card molecule waardoor ik alle cards in de carrousel te zien krijg. Dit heb ik als volgt gedaan

``` svelte
<script>
    import {Button} from '$lib/index'
    export let bookUrl
    export let bookTitle
    export let bookAuthor
    export let bookInleverdatum
    export let bookUitleendatum
    export let buttonText
</script>
<article>
    <img src="{bookUrl}" alt="foto van {bookTitle}" loading="lazy">
    <section class="info">
        <p class="p__title">{bookTitle}</p>
        <p>{bookAuthor}</p>
        <section class="s__date">
            <section>
                <p class="p__title">Uitleendatum:</p>
                <p>{bookUitleendatum}</p>
            </section>
            <section>
                <p class="p__title">Inleverdatum:</p>
                <p>{bookInleverdatum}</p>
            </section>
        </section>
        <Button buttonText="verlengen" />
    </section>
</article>
```
> *Dit is de card molecule

Daarna heb ik deze in de page.svelte gelooped met een for each loop.

```svelte
<script>
    import { Card, Navbar, Table, Title, Subtitle, Button } from '$lib/index.js';
    export let data;
    // console.log(data)
</script>

<!-- <Navbar bookImage="https://avatars.githubusercontent.com/u/74552944?v=4"/> -->

<section class="page_section carrousel">
    <h1>Uitleningen en verlengen</h1>
    <p>
        U kunt hier materialen verlengen voor de gebruiksvriendelijke leenperiode van het materiaal. 
        Deze gaat in op de dag waarop u verlengt. Het is niet zinvol om materialen tweemaal snel achter elkaar te verlengen. 
        Onze medewerkers kunnen de materialen wel voor een langere periode verlengen, bijvoorbeeld als u op vakantie gaat.
    </p>
    <section class="carrousel_section
    ">
        {#each data.uitleengeschiedenis1 as book}
        <Card
            bookTitle="{book.title}"
            bookAuthor="{book.author}"
            bookUrl="{book.image.url}"
            bookInleverdatum="{book.inleverdatum}"
            bookUitleendatum="{book.uitleendatum}"
        >
        </Card>
        {/each}
        <!-- ------------------------------------------- -->
        <!-- tweede foreach loop vanwege gebrek aan data -->
        <!-- ------------------------------------------- -->
        {#each data.uitleengeschiedenis1 as book}
        <Card
            bookTitle="{book.title}"
            bookAuthor="{book.author}"
            bookUrl="{book.image.url}"
            bookInleverdatum="{book.inleverdatum}"
            bookUitleendatum="{book.uitleendatum}"
            buttonText="verlengen"
        >
        </Card>
        {/each}
    </section>
</section>
```
> *Dit is de page.svelte

### Table (molecule)
De table is mij wel gelukt om deze dynamisch te maken met data uit hygraph. Hiervoor heb ik een bron gebruikt van het internet (deze is [hier](https://italo-silva.medium.com/svelte-how-to-create-a-dynamic-table-component-1c7d33a307e3) te vinden). Door de afwezigheid van een teamlid heb ik deze opgepakt en heb ik hem als volgt opgebouwd.

Als eerst heb ik er dus een molecule van gemaakt dus daar heb ik een .svelte bestand voor aangemaakt in de molecule folder. Vervolgens heb ik een basic html tabel structuur aangebracht en deze verwerkt in de .svelte bestand. Vervolgens heb ik de tutorial bestudeerd en deze overgenomen in mijn eigen code.

```svelte
<section>
    <table>
        <thead>
            {#each Object.keys(tableData[0]) as columnheading}
                <th>{columnheading}</th>
            {/each}
        </thead>
        <tbody>
            {#each Object.values(tableData) as row}
                <tr>
                    {#each Object.values(row) as cell}
                        <td>{cell}</td>
                    {/each}
                </tr>
            {/each}
        </tbody>
    </table>
</section>
```

Hier maak ik een for each loop die zal bepalen wat de table head wordt. Doormiddel van de `Object.keys(tableData[0])` pakt hij van alle objecten steeds de key oftewel de field names om deze te gebruiken als heading van de table.
```svelte
<thead>
    {#each Object.keys(tableData[0]) as columnheading}
        <th>{columnheading}</th>
    {/each}
</thead>
```

Hier beneden is te zien hoe ik nogmaals een for each loop gebruik waardoor ik kan bepalen wat de inhoud wordt van de table body. Doormiddel van de `Object.values(tableData)` pakt hij de values van de objecten en gebruikt hij deze in de body van de table voor de table rows.
```svelte
<tbody>
    {#each Object.values(tableData) as row}
        <tr>
            {#each Object.values(row) as cell}
                <td>{cell}</td>
            {/each}
        </tr>
    {/each}
</tbody>
```

Als laatst importeer ik de molecule naar de page.svelte en gebruik ik hem als een element. Wat me dan alleen nog te wachten staat is het vertellen wat de data is die ik mee geef aan dit element/molecule. Omdat ik in de molecule vertelde dat er later nog data komt die ik in een andere pagina wil bepalen door dit component een lege variabele mee te geven. Kan ik de variabele nu data meegeven zodat deze niet meer leeg is. De variabele is in dit component de `tableData=""` en de data die ik mee geef is `data.uitleengeschiedenis1`
```svelte
<Table 
    tableData="{data.uitleengeschiedenis1}">
</Table>
```

## Importeren van alle componenten
Omdat we nu van bijna alles componenten kunnen maken om deze te hergebruiken, kan het zijn dat het heel erg rommelig wordt boven in de file bij de scripts omdat je van alles moet importeren. Daarom hebben wij dan ook meegekregen in de les om dat om een nettere manier te doen. In de lib folder zit een index.js en daar export je alle components zodat je niet in elke bestand hoeft aan te geven waar alle componenten vandaan komen maar kan je ze allemaal importeren vanuit één plek oftewel de index.js.

Als je alle componenten hebt gemaakt dan zal het importeren van alle atoms, molecules & organisms (componenten) er zo uit zien in de index.js. Zelf heb ik een orde gemaakt van atoms molecules en organisms zodat ik een beter overzicht heb op waar alles staat.
```svelte
// Hier export je alle atoms ----------------------------------------------------------------------------------------------------------------
// Hier export je alle atoms ----------------------------------------------------------------------------------------------------------------
// Hier export je alle atoms ----------------------------------------------------------------------------------------------------------------
export { default as Title } from './atoms/headings/title.svelte'
export { default as Subtitle } from './atoms/headings/subtitle.svelte'
export { default as Heading3 } from './atoms/headings/heading3.svelte'
export { default as Heading4 } from './atoms/headings/heading4.svelte'
export { default as Heading5 } from './atoms/headings/heading5.svelte'
export { default as Heading6 } from './atoms/headings/heading6.svelte'
export { default as Link } from './atoms/link.svelte'
export { default as Button } from './atoms/button.svelte'


// Hier export je alle molecules ------------------------------------------------------------------------------------------------------------
// Hier export je alle molecules ------------------------------------------------------------------------------------------------------------
// Hier export je alle molecules ------------------------------------------------------------------------------------------------------------
export { default as Card } from './molecules/card.svelte'
export { default as Carrousel } from './molecules/carrousel.svelte'
export { default as Table } from './molecules/table.svelte'


// Hier export je alle organisms ------------------------------------------------------------------------------------------------------------
// Hier export je alle organisms ------------------------------------------------------------------------------------------------------------
// Hier export je alle organisms ------------------------------------------------------------------------------------------------------------
export { default as Chatbot } from './organisms/chatbot.svelte'
export { default as Navbar } from './organisms/navbar.svelte'

```

Doordat je alles in de index.js export ziet je script met het importeren van components er zo uit
```svelte
<script>
    import { Card, Navbar, Table, Title, Subtitle, Button } from '$lib/index.js';
    export let data;
</script>
```

en niet zo
```svelte
<script>
    import Button from '$lib/atoms/button.svelte';
    import Subtitle from '$lib/atoms/headings/subtitle.svelte';
    import Title from '$lib/atoms/headings/title.svelte';
    import Card from '$lib/molecules/card.svelte';
    import Table from '$lib/molecules/table.svelte';
    export let data;
</script>
```

# Branches mergen
We hebben voor de sprintreview al onze branches gemerged. Vervolgens linkte we al onze pagina's met de navbar, we waren hier de hele dag mee bezig. Ondanks wat ontbrekende elementen die we op het laatste moment moesten maken, konden we de volgende dag onze site opleveren.

## Samen onze componenten bouwen en mergen
<img src="https://github.com/Trisjan/dont-repeat-yourself-component-library/assets/112855849/c7fcec57-0390-481b-8546-15f9ca8e4e66" width="200" height="400"/>

<img src="https://github.com/Trisjan/dont-repeat-yourself-component-library/assets/112855849/c50f92cc-2834-4bda-8e8f-bd03330de2ad" width="800" height="550"/>

