
<img width="149" alt="Schermafbeelding 2023-04-20 om 17 04 03" src="https://user-images.githubusercontent.com/112857444/233407715-125f8719-2531-4102-b303-7d4afb5d2acd.png">

<br>

Voor deze opdracht was het de bedoeling om de performance van een bestaande website te onderzoeken. Ik heb gekozen uiteindelijk gekozen voor Youtube, omdat ik benieuwd was met al het videomateriaal hoe de website presteert.

<img width="943" alt="Schermafbeelding 2023-04-20 om 16 48 44" src="https://user-images.githubusercontent.com/112857444/233407892-2b240770-a1d2-4b29-b1d9-feaf1b3e41cb.png">

De prestatie van Youtube is erg laag. Maarliefst 36%. En dan nog niet te hebben over al de andere factoren ernaast in het oranje, dat je niet zou verwachten voor een website als Youtube. 

<img width="954" alt="Schermafbeelding 2023-04-20 om 16 48 54" src="https://user-images.githubusercontent.com/112857444/233427727-ef689937-0c4b-48f9-99bb-062cc21d9dd3.png">


## Largest Contentful Paint (LCP)

<strong>Wat is het?:</strong>
<br>
LCP meet de laadssnelheid van de pagina en laat zien wat wanneer het grootste element is ingeladen op de pagina in sec. door een handige tijdlijn. Voor de beste gebruiksvriendelijkheid is het het best om te streven naar 2.5s sec of minder.  

<strong>Wat meet het?:</strong>
<br>
LCP meet de rendertijd die nodig is om het grootste element op een pagina volledig in te laden.

<strong>Hoe kan je het verbeteren?:</strong>
<br>
- De laadtijd van afbeeldingen / video’s verbeteren
- De serverreactietijd verkorten
- JavaScript en CSS optimaliseren

<strong>Analyse Youtube:</strong>
<br>
Laadtijd: 3.8sec. Dit duurt te lang. Youtube zou dit kunnen verbeteren door niet gebruikte Javascript te beperken, de grootste afbeelding  eerst inladen, niet gebruikte css beperken en de eerste reactietijd van de server verkorten.   

<br>

<img width="949" alt="Schermafbeelding 2023-04-20 om 16 42 00" src="https://user-images.githubusercontent.com/112857444/233433471-8bb508ce-d5fd-4204-80c2-a4a58d195972.png">


## Cumulative Layout Shift (CLS)

<strong>Wat is het?:</strong>
<br>
CLS is een metric om te zien hoe visueel stabiel de pagina’s op de website zijn. Er wordt hierbij gekeken naar onverwacht verschuivende elementen die de layout van de pagina veranderen.  

<strong>Wat meet het?:</strong>
<br>
Om de lay-outverschuivingsscore te berekenen kijkt de browser naar de grootte van het kijkvenster en de beweging van onstabiele elementen in het kijkvenster tussen twee frames. Twee metingen van die beweging zijn: de impactfractie en de afstandsfractie.

<strong>Hoe kan je het verbeteren?:</strong>
<br>
- Maak altijd gebruik van ‘size attributes’ voor je afbeeldingen en video’s. De browser weet dan direct hoe groot de ruimte is voor de afbeelding en video en zorgt er dus voor dat elementen niet gaan verspringen.
- Voeg nooit content toe boven content dat al is ingeladen (behalve na een interactie van de bezoeker/gebruiker).
- Als je animaties gebruikt, zorg er dan voor dat je de animatie niet veranderd, maar de property van de animatie.

<strong>Analyse Youtube:</strong>
<br>
Laadtijd: 0s. Dit is top en er is dus geen verbetering nodig. 



## First Contentful Paint (FCP)

<strong>Wat is het?:</strong>
<br>
FCP lijkt erg op LCP omdat ze allebei meten wanneer de inhoud op een pagina volledig is geladen. Het verschil is dat First Contentful Paint, kijkt naar het eerste element dat geladen is. Voor de beste gebruiksvriendelijkheid is het het best om te streven naar 1.8s sec of minder. 

<strong>Wat meet het?:</strong>
<br>
FCP meet de rendertijd die nodig is om het eerste element op een pagina volledig in te laden.

<strong>Hoe kan je het verbeteren?:</strong>
<br>
- Weergave blokkade door CSS omzeilen.
- Met code kan je ervoor zorgen dat de tekst en het font eerst worden geladen.
- HTML, CSS en JavaScript bestanden comprimeren. 

<strong>Analyse Youtube:</strong>
<br>
Laadtijd: 2.4s. Dit duurt te lang. Youtube kan dit verbeteren door niet-gebruikte css te beperken, weergaveblokkade te omzeilen en reactietijd van de server te verkorten. 

## Speed Index (SI)

<strong>Wat is het?:</strong>
<br>
SI bepaalt de laadtijd van zichtbare delen op de pagina. 

<strong>Wat meet het?:</strong>
<br>
SI meet hoe snel inhoud visueel wordt weergegeven bij het laden van de pagina.

<strong>Hoe kan je het verbeteren?:</strong>
<br>
- Verminder de uitvoeringstijd van JavaScript
- Laadt content boven de vouw als eerste.
- Optimaliseer de code van je website
- Ga voor de ware grootte van afbeeldingen en comprimeer ze. 

<strong>Analyse Youtube:</strong>
<br>
Laadtijd: 6.5s. Dit duurt te lang. Youtube kan dit verbeteren door alle bovenstaande informatie toe te passen, zodat de snelheid binnen de 3.5s blijft. 


## Total Blocking Time (TBT)

<strong>Wat is het?:</strong>
<br>
TBT meet hoe lang het duurt dat een pagina bij het laden geblokkeerd word, wat inhoud dat een bezoeker op dat moment nog niets kan doen op een webpagina.

<strong>Wat meet het?:</strong>
<br>
TBT meet de totale hoeveelheid tijd dat een pagina is geblokkeerd om te reageren op bijvoorbeeld muisklikken etc. 

<strong>Hoe kan je het verbeteren?:</strong>
<br>
- Gebruik zo min mogelijk JavaScript.
- Gebruik zo min mogelijk externe scripts.
- Verwijder niet gebruikte Google Fonts.

<strong>Analyse Youtube:</strong>
<br>
Laadtijd: 2130ms. Om een goede score te krijgen moet de TBT onder 300ms (300ms is 0,3 seconde) zijn. Boven de 600ms zullen mensen sneller geneigd zijn om van je website af te gaan en is het dus belangrijk om te gaan verbeteren. Youtube moet hier dus aan werken en kan het verbeteren door de bovenstaande opsomming te bekijken en toe te passen. 

## Aanbeveling 

<img width="956" alt="Schermafbeelding 2023-04-20 om 16 49 09" src="https://user-images.githubusercontent.com/112857444/233566928-08f97e43-f352-4361-b8bd-8b5888881d73.png">


## Diagnostisch 

<img width="951" alt="Schermafbeelding 2023-04-20 om 16 49 16" src="https://user-images.githubusercontent.com/112857444/233567165-658ab6fe-84db-4561-a551-cbb7830284b3.png">













## Links

Website:
https://www.youtube.com/

<br>

PageSpeed url:
https://pagespeed.web.dev/analysis/https-www-youtube-com/urdp6gfe78?form_factor=mobile

<br>

<strong>Rapport van 20 apr 2023 16:41:01</strong>


















