Om mijn applicatie te realiseren heb ik een stack gebruik die mij de laatste tijd erg in de smaak valt.

## De Stack

De **S.T.T.H.** Stack
- Sveltekit
- Typescript
- Tailwind
- Hypgraph CMS

### Sveltekit

Als framework heb ik sveltekit gekozen omdat ik tot nu toe alleen nog maar goeie ervaringen heb met svelte. Het heeft support voor meerdere soorten rendering (SSG, SSR en CSR) en heeft heel veel ingebouwde die features waar React of Vue van zou kunnen leren. Daarnaast blijft het dicht bij de web standaarden waardoor er vaak niet veel onnodige JavaScript bij komt kijken.

<img src="https://user-images.githubusercontent.com/30351629/214394863-e059be63-37ec-4002-8909-8aecdc9d0868.png" alt="sveltekit" width="150" />



### TypeScript

Typescript is naar mijn mening een package die iedere developer tegenwoordig zou moeten gebruiken. Typescript voorkomt heel veel potentiele errors en geeft automatische code completion. Het maakt de DX een stuk beter.

<img src="https://user-images.githubusercontent.com/30351629/214393534-8e8f5e31-0e83-4bd9-95f1-35ba9ed11c71.png" alt="typescript" width="150" />

### Tailwind

Het kan bij FDND soms nog wel eens een controversieel onderwerp zijn: Tailwind. Na alle heisa die zich recent op Twitter voordeed heb ik toch besloten om het een keer te proberen. Na een goeie middag geoefend te hebben moet ik zeggen dat het erg beviel. Tailwind kan helpen met snel prototypen en een mooi product te bouwen. Ik ben er nog niet volledig behendig in maar weet wel dat ik dit in de toekomst vaker ga gebruiken.

<img src="https://user-images.githubusercontent.com/30351629/214394656-e41b1894-14e7-42f5-a0fd-04475568e3f9.png" alt="tailwindcss" width="150" />

### Hypgraph CMS
Na een paar keer Hypgraph gebruikt te hebben heb ik ervaren dat een CMS is wat zo makkelijk te gebruiken is en zo veel opties heeft. Daarnaast heeft Hygraph ook GraphQL support en dat is voor mij ook een pluspunt. Het was daarom ook een makkelijke keuze toen ik een backend moest kiezen voor dit project. Let's go Hypgraph!

<img src="https://user-images.githubusercontent.com/30351629/214395364-b231d2c2-ead5-418b-bfa6-5fa2273e2195.png" alt="hypgraph" width="150" />


## Bouwen

Tijdens het bouwen kwam ik erachter dat mijn ontwerp met de sidebar geen goed idee was. Ik wou namelijk de mogelijkheid hebben om links te delen. Als ik dit had gewild op een enkele pagina had ik moeten werken met client side routing. Dit was gewoon veel extra omschrijven en dit zorgt er ook voor dat er veel client side javascript bij kwam kijken. Daarom heb ik het besluit genomen om een detail pagina te bouwen.

Tijdens het maken van de detail pagina ben ik bezig geweest met OpenGraph meta tags. Deze zorgen ervoor dat als je een link deelt via socials (facebook, twitter, whatsapp, slack, etc.) dat er een title, plaatje en beschrijving bij komen te staan. Hiervoor moest ik een kleine versie van het plaatje krijgen uit het CMS dan dat ik daadwerkelijk gebruiker voor de page render. Gelukkig heb ik dit kunnen oplossen met behulp van GraphQL aliasses.

Met deze query haal ik 2 plaatjes op.
1. Met een breedte van 1024
2. Met een breedte van 400 (Voor de og:image)

```graphql
afbeelding {
  ogImage: url (
    transformation: {
      image: {resize: { width: 1024, fit: clip}}
    }
  )
  url (
    transformation: {
      image: {resize: { width: 400, fit: clip}}
    }
  )
}
```
Hygraph CMS Assets transformations zijn awesome!


