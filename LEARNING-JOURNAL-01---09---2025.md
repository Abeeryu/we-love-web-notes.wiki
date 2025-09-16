# Learning Journal

## 01 - 09 - 2025

We gaan samenwerken met een nieuwe team en maken afspraken over de samenwerking. We gaan een squadpage ontwerpen met het gebruik van Sveltekit.

## Formuleer leervragen:

Formulier twee of drie leervragen als uitgangpunt voor deze sprint?

1. Hoe kan ik beter worden in Javascript?
2. Hoe kan ik met mobile first beginnen?
3. Time management? Niet verlegen om vragen te stellen???????

## Teamcanvas en Projectboard:

We hebben als eerste teamcanvas ingevuld en afspraken vasgesteld in [CONTRIBUTING.md](http://contributing.md/), daarna hebben we een projectboard gemaakt als issues en eeb beetje ingevuld met afspraken en we gaan hem een bij een invullen.

We gaan nu elk ons eigen schets maken (mobile en browser) voor de squadpage, daarna op woensdag aan elkaar te laten zien en besluiten nemen over uiteindelijke ontwerp.

## 03 - 09 - 2025

## Schetsen:

### Mijn schets:

<img width="653" height="435" alt="Screenshot 2025-09-03 151638" src="https://github.com/user-attachments/assets/7561eafb-5da5-4833-913c-80f49251e644" />

<img width="579" height="376" alt="image" src="https://github.com/user-attachments/assets/5fe7cf4b-9cab-4b5f-9ae8-4072889e591f" />

### Alisa schets:

<img width="618" height="677" alt="Screenshot 2025-09-04 022503" src="https://github.com/user-attachments/assets/5bc18828-006b-45f8-a69d-cbf7994c4d19" />

We hebben besloten om het design van Alisa te gebruiken en ook een moodboard klaar gemaakt.

<img width="1144" height="837" alt="Screenshot 2025-09-04 213601" src="https://github.com/user-attachments/assets/f0b080b7-60ba-4138-9d66-bd22c4b79e2e" />

We beginnen met live code rendering , daarna hebben we wat we hebben geleerd in ons squad page verwerkt. We moesten data ophalen vanuit Directus en tonen in ons SvelteKit project, ook hebben we filter gebruiken in de data van Directus.

We hebben de data verwerken in sveltekit en een overzichtspagina voor ons squad page gemaakt met alle studenten. Ook hebben we een detailpagina gemaakt, hier kan je de informatie van elke persoon zien. We hebben folders gemaakt voon onze routes omdat svelteKit op basis van folder based routing werkt.

Nu hebben we twee pagina's gemaakt en we gaan verder werken aan het design.

## Leervragen

1. Welke verschillen merk je tussen het ophalen van data in Node+Liquid (jaar 1) en in Svelte+SvelteKit?

SvelteKit werkt op basis van folder based routing. Dus al je routes zitten in 'mappen' (folders). De GET en POST requests worden onder water afgehandeld. Elke route heeft een o.a. een server en component (view) bestand. Data kan worden geimporteerd in de view van het component (data kan server-side of client-side opgehaald worden via load.

In Node+Liquid pagina’s zijn meestal templates met placeholders voor data. We gebruiken voor routes Express: app.get('/pagina', ...)).
Data wordt op de server opgehaald voor renderen.

SvelteKit: dynamisch, reactief, en flexibeler voor moderne webapps.

Node+Liquid: statisch en server-georiënteerd.

## 05 - 09 - 2025

Zelfstandig code en design review.

We hebben 2 versie van de het ontwerp gemaakt. En een beetje de taken verdelen.

<img width="896" height="559" alt="Screenshot 2025-09-05 111325" src="https://github.com/user-attachments/assets/2cf850dd-8e49-4ab8-94ae-9374f5add0dc" />

Ik ga de details pagina doen met de searchbar en scroll down functie van overzichtpagina doen.

We hebben vandaag een kennismakingsgesprekken als groepjes met Dorien gehad. Vanaf volgende week gaan ze het een bij een doen.
Daarna gaan we de code-design review zelfstandig doen. We moeten feedback vragen aan klassgenoten naar onze werkende website en het figma design. Elke student moet aan twee andere teams feedback geven en minimaal drie issues per team achter laten op de repository (dus minimaal zes issues per student!).

Later in de middag hebben we mini-expo. We gaan de eerste jaar feedback geven op hun visitekaartje en we gaan ons squad pagina aan hun laten zien. Na de expo gaan we een kennismakingsborrel houden waar we ons toekomstige mentee's alvast kunnen ontmoeten.

## Opdracht:

https://github.com/fdnd-task/your-tribe-for-life-squad-page/blob/main/docs/code-design-review-week-1.md

## 08/09/2025

We hebben het vaandag over transitions en animaties.

Loading en view transitions.

![WhatsApp Image 2025-09-08 at 4 15 34 PM](https://github.com/user-attachments/assets/36b92a8f-137a-49b3-bda0-42288c9c5c24)

## Opdracht: 

verzamel inspiratie in Figma voor elk soort animatie.

https://www.figma.com/design/z6f8deknVfTrfKuwcA34z4/Squadpage-FDND?node-id=0-1&t=zaQ0Kz2EGV7GNVW8-1

<img width="1015" height="800" alt="Screenshot 2025-09-10 160038" src="https://github.com/user-attachments/assets/192013ce-a927-4bfb-984c-97c2cec833b4" />

### Loading animatie:

Gebruik classes voor animaties doe je wil hergebruiken, zo houd je animatie code DRY.
Gebruik delays (stagger animatie) om je animaties als een waterval af te laten spelen.


### View transitions

Is ideeal voor filteren, sorteren.
animeren tussen twee states
snapshots
de "root"
werken op basis van keyframes: Met keyframes geef je elementen start styling om ze te verbergen, bijvoorbeeld met transform en opacity.

dev tools -> drie punten -> more tools -> animations

::view-transition pseudoelement.

Je kan view-transition ook naam geven (view-transitions-name style="--vt: image-1" of dan "image-2")

![Uploading WhatsApp Image 2025-09-11 at 7.24.37 PM.jpg…]()

Transition kan met view transition en ook met jvascript:

if (document.startViewTransition) {

## Opdracht:

We hebben een opdracht gekregen om te bedenken welke animaties gaan we gebruiken op de overzicht pagina.

We gaan loading animatie gebruiken.

https://github.com/users/aliceafanasieva/projects/14/views/1?pane=issue&itemId=127853085&issue=aliceafanasieva%7Cyour-tribe-for-life-squad-page%7C38

## 10/09/2025

Vandaag hebben we het over Epics, Userstories en Taken.

![WhatsApp Image 2025-09-11 at 7 44 14 PM](https://github.com/user-attachments/assets/d2b2dd57-3c91-4442-91e1-569e22f493ee)

![WhatsApp Image 2025-09-11 at 7 24 37 PM (1)](https://github.com/user-attachments/assets/4749be81-0f23-4322-966b-7d14178287c4)

![WhatsApp Image 2025-09-11 at 7 24 37 PM (2)](https://github.com/user-attachments/assets/c29d2f95-4c9f-475d-a20a-01412f77b1b1)

![WhatsApp Image 2025-09-11 at 7 24 37 PM (4)](https://github.com/user-attachments/assets/9350b993-1410-47dd-9a4e-25eac4c8b1d5)

<img width="975" height="606" alt="Screenshot 2025-09-11 194849" src="https://github.com/user-attachments/assets/b853ac6f-549c-42a9-b354-64a7ea5acfba" />

Daarna hebben we een paar opdrachten gedaan:

[Planning poker voor tijdinschatting:](https://github.com/fdnd-task/your-tribe-for-life-squad-page/blob/main/docs/prioriteren.md)

## Opdracht 1:

1. Zoek met je team online naar voorbeelden van epics, schrijf er 1 op het bord
2. Zoek met je team online naar voorbeelden van user stories, schrijf er 2 op het bord
3. Bepaal welk type gebruiker jullie site gaat gebruiken

![WhatsApp Image 2025-09-11 at 7 24 37 PM (5)](https://github.com/user-attachments/assets/431d8b36-87e0-4ebc-8bd2-017910463f45)

## Opdracht 2:

Maak in retrospect (dit betekent achteraf) een ‘epic’ en user stories voor jullie squadpage.

<img width="440" height="700" alt="Screenshot 2025-09-11 195610" src="https://github.com/user-attachments/assets/1e69d400-bb75-44a8-8f8a-9414bc4b485f" />
<img width="403" height="453" alt="Screenshot 2025-09-11 195625" src="https://github.com/user-attachments/assets/16094c7d-2ace-4d3a-8205-b2bce61748ae" />
<img width="400" height="152" alt="Screenshot 2025-09-11 195644" src="https://github.com/user-attachments/assets/557bd0d9-e8ea-40cd-a1f4-3d42f1e1ed16" />

Na het schrijven van de user stories is het tijd om gezamelijk in te schatten hoeveel werk er in elke elke user story gaat zitten. Inschattingen in tijd zijn over het algemeen heel lastig. Hier heeft de Scrum methodiek een oplossing voor namelijk planning poker.

### Planning poker

is een tool om gezamelijk het werk op basis van complexiteit in inspanning in te schatten. Je gebruikt hiervoor de Fibonacci reeks.

Normaal gesproken doe je planning poker sessies op user stories, dus je schat de hoeveelheid werk in van een hele story. Omdat we nu midden in de sprint zitten gaan we de taken pokerplannen.

Schaal:
? 0 1 2 3 4 5 8 13

## Opdracht 3:

Doe de planning poker op alle taken in je projectboard.

![WhatsApp Image 2025-09-11 at 7 24 37 PM (6)](https://github.com/user-attachments/assets/a3732bab-03b1-4966-b47e-c2b952450827)

### MoSCoW Prioriteren

Met MoSCoW bepaal je welke user stories of taken belangrijker zijn dan andere:

Must have
Should have
Could have
Won’t have (this time)



## 12-09-2025

We hebben een we love web session gehad van Tolga Doganer over wat heb hij voor projecten in de fdnd gedaan, wat hij deed na de afstuderedn en heb hij een een baan gevonden en hoe.

Later hebben we code en design review met een andere team gedaan.

## 15-09-2025

We hebben informatie over de herkansing van de eerste jaar ontvangen van Koop.

Later behinnen we met Components.

https://github.com/fdnd-task/your-tribe-for-life-squad-page/blob/main/docs/components.md#doel-van-de-opdracht

## Components

Over Sveltekit principes en het hergebruiken van herhaalde stukken code in layouts, componenten en utilities.

## Doel van de opdracht
1. Je snapt **file-based routing** en kunt dit toepassen in het project
2. Je kunt werken met **+layout.svelte**
3. Je kunt gegevens inladen met de Directus SDK in **load functions**
4. Je kunt werken de lib en deelt code op in **componenten** (en utilities?)
5. Je hebt een keer iets gehoord over **runes in Svelte**
6. Je hebt de** reactivity hack** in werking gezien en kunt die copy-pasten als dat nodig is
7. Je hebt een voorbeeld gezien van werken met gebruikersdata dmv. **forms en actions**

We hebben tutorial gevolgen over news.fdnd.nl


1. **file-based routing**

uuid slope route - je krijgt dit als parameter
auth - autenticatie route

Je kan route maken:
maak een map, daarna maake een bestaand in - +page.svelte

2. **+layout.svelte**


Layout is een sjablon voor alle svelte. Hier staat alles wat in alle paginas moet zijn.

<script> import '$lib/assets/style.css' import { Logo } from ' $lib ' * * * andere imports etc * * * let { children, data } = $props( ) </script>
svelte:head
Wat hier staat wordt in head van alle route files gezet
in app.html - %sveltekit.head%

In app.html -

%sveltekit.body%
" {@render children?.()} Layout.svelte geldt voor alle mapjes in dezelfde mapje.
Load functions
https://www.npmjs.com/package/@directus/sdk

**Working with components**

Begin altijd met hoofdletter, anders gaat het niet werken.

Components belangrijk om code niet te herhalen.
Recursive componenten - nested component dat zichzelf importeert.

Componenten in assets

Als je SVG’s in assets plaatst in plaats van als gewone afbeelding, kun je de CSS ervan makkelijker aanpassen (zoals kleur en grootte).

Je kunt ook JavaScript toevoegen aan de SVG.

Hierdoor krijg je veel meer mogelijkheden om SVG’s direct binnen je Svelte-component te gebruiken.

Bovendien ziet de SVG er netter en overzichtelijker uit in de HTML.

**Runes**

$props → rune die de eigenschappen (properties) van een component bevat.

$state → rune voor een reactieve state; de variabele verandert automatisch mee wanneer de waarde wordt aangepast.

$effect → functie die wordt uitgevoerd telkens wanneer $state verandert, zodat de state ook echt reageert.

$bindable → maakt het mogelijk om een eigenschap van een child-component te koppelen aan de parent; een wijziging in het kind wordt direct doorgevoerd in de ouder.

$host → wordt gebruikt om custom events te versturen, bijvoorbeeld bij een klik op een knop in een formulier, zodat de afhandeling elders in je project kan gebeuren.

**Reactivity**

Reply gebruiken

Let Replayto = $state (link.comments.find(comment => comment.id = data.replayto))
$effect ((

zonder $effect gaat replay niet werken.

**Forms and Actions**

Dit komt later.

### Opdracht 1

opdracht 1: https://github.com/aliceafanasieva/your-tribe-for-life-squad-page/issues/57

### Opdracht 2

opdracht 2: https://github.com/aliceafanasieva/your-tribe-for-life-squad-page/issues/59

## Leervragen

1. Wat zijn sveltekit layouts en hoe kan je die toepassen in een web project?

Layouts zijn sjablonen die gedeeld worden door meerdere pagina’s in je SvelteKit-project.

Ze zorgen ervoor dat je niet steeds dezelfde structuur hoeft te herhalen.

Voorbeeld: een navigatiebalk of footer die op elke pagina hetzelfde is.

👉 Toepassing in een project:

Je maakt een bestand +layout.svelte in een map.

Alles wat je hierin schrijft (bv. <nav>, <footer>) wordt automatisch rond de inhoud van de child-pagina’s geplaatst.

<!-- src/routes/+layout.svelte -->
<nav>🌐 Navigatie</nav>
<slot /> <!-- hier wordt de child-pagina getoond -->
<footer>© 2025 Mijn Project</footer>

2. Wat zijn componenten en hoe kan je die toepassen in een web project?

Een component is een herbruikbaar blok code (HTML, CSS, JS) dat je één keer schrijft en overal kunt gebruiken.

Denk aan een button, kaart, of formulier-veld.

👉 Toepassing in een project:

Je maakt een bestand Button.svelte.

Je hergebruikt het waar je maar wilt:

<!-- Button.svelte -->
<button class="primary">{text}</button>

<script>
  export let text = "Klik hier";
</script>

<!-- Gebruik in een pagina -->
<Button text="Opslaan" />
<Button text="Annuleren" />

3. Kies een van de principes: file-based routing, load functions, runes (reactivity hack) of forms en actions. Leg uit hoe je het gekozen principe kunt toepassen in een web project.

SvelteKit gebruikt bestandsnamen om automatisch routes (pagina’s) te maken.

👉 Hoe werkt het?

Een bestand src/routes/about/+page.svelte wordt automatisch bereikbaar op /about.

Een bestand src/routes/blog/[id]/+page.svelte maakt een dynamic route → /blog/1, /blog/2, enz.

👉 Toepassing in een project:
Stel je maakt een portfolio:

src/routes/
 ├─ +page.svelte          → Homepagina (/)
 ├─ about/+page.svelte    → Over mij (/about)
 └─ projects/[id]/+page.svelte → Projectdetails (/projects/1)

Hierdoor hoef je geen aparte router in te stellen — SvelteKit regelt alles voor je.

Load functions

Een load functie haalt data op voordat een pagina rendert.

Handig voor API-calls, database of parameters uit de URL.

👉 Voorbeeld: projectdetail ophalen uit API

<!-- src/routes/projects/[id]/+page.svelte -->
<script>
  export let data;
</script>

<h1>{data.project.title}</h1>
<p>{data.project.description}</p>

<!-- src/routes/projects/[id]/+page.js -->
export async function load({ params, fetch }) {
  const res = await fetch(`/api/projects/${params.id}`);
  const project = await res.json();
  return { project };
}


➡️ Bij het openen van /projects/1 wordt automatisch het juiste project geladen.

🔹 Runes (reactivity hack)

Runes zijn speciale SvelteKit hulpfuncties voor reactiviteit.

Bijvoorbeeld $state, $props, $effect.\
Ze zorgen dat variabelen automatisch meeveranderen als de state verandert.

👉 Voorbeeld: teller met $state

<script>
  let count = $state(0);

  function increment() {
    count++;
  }
</script>

<button on:click={increment}>Klik: {count}</button>


➡️ Elke keer dat je klikt, wordt count direct geüpdatet in de UI.