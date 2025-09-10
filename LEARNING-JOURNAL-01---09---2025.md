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

Node+Liquid: statisch en server-georiënteerd, 


**2. Waar liep je vast, en hoe heb je dat opgelost?  (LATER)**



## 05 - 09 - 2025

We hebben 2 versie van de het ontwerp gemaakt. En een beetje de taken verdelen.

<img width="896" height="559" alt="Screenshot 2025-09-05 111325" src="https://github.com/user-attachments/assets/2cf850dd-8e49-4ab8-94ae-9374f5add0dc" />

Ik ga de details pagina doen met de searchbar en scroll down functie van overzichtpagina doen.

We hebben vandaag een kennismakingsgesprekken als groepjes met Dorien gehad. Vanaf volgende week gaan ze het een bij een doen.
Daarna gaan we de code-design review zelfstandig doen. We moeten feedback vragen aan klassgenoten naar onze werkende website en het figma design. Elke student moet aan twee andere teams feedback geven en minimaal drie issues per team achter laten op de repository (dus minimaal zes issues per student!).

Later in de middag hebben we mini-expo. We gaan de eerste jaar feedback geven op hun visitekaartje en we gaan ons squad pagina aan hun laten zien. Na de expo gaan we een kennismakingsborrel houden waar we ons toekomstige mentee's alvast kunnen ontmoeten.

## Leervragen

1. Hoe bereid je een degelijke feedbacksessie voor?

2. Hoe geef je jouw feedback?

3. Hoe verwerk je ontvangen feedback?



## 08/09/2025

We hebben het vaandag over transitions en animaties.

Loading en view transitions.

## Opdracht: 

verzamel inspiratie in Figma voor elk soort animatie.

https://www.figma.com/design/z6f8deknVfTrfKuwcA34z4/Squadpage-FDND?node-id=0-1&t=zaQ0Kz2EGV7GNVW8-1

<img width="1015" height="800" alt="Screenshot 2025-09-10 160038" src="https://github.com/user-attachments/assets/192013ce-a927-4bfb-984c-97c2cec833b4" />

Keyframes
Met keyframes geef je elementen start styling om ze te verbergen, bijvoorbeeld met transform en opacity.

Gebruik classes voor animaties doe je wil hergebruiken, zo houd je animatie code DRY.
Gebruik delays (stagger animatie) om je animaties als een waterval af te laten spelen.
View transitions
animeren tussen twee states
snapshots
de "root"
werken op basis van keyframes
dev tools -> drie punten -> more tools -> animations

::view-transition pseudoelement.

Je kan view-transition ook naam geven (view-transitions-name style="--vt: image-1" of dan "image-2")

Javascript:

if (document.startViewTransition) {

of browser dat ondesteund

Voorbeeld van naamgeving:
.animation-fade-in--up


