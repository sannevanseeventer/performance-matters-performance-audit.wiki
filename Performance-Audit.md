
<img width="149" alt="Schermafbeelding 2023-04-20 om 17 04 03" src="https://user-images.githubusercontent.com/112857444/233407715-125f8719-2531-4102-b303-7d4afb5d2acd.png">

<br>

Voor deze opdracht was het de bedoeling om de performance van een bestaande website te onderzoeken. Ik heb gekozen uiteindelijk gekozen voor Youtube, omdat ik benieuwd was met al het videomateriaal hoe de website presteert.

<img width="943" alt="Schermafbeelding 2023-04-20 om 16 48 44" src="https://user-images.githubusercontent.com/112857444/233407892-2b240770-a1d2-4b29-b1d9-feaf1b3e41cb.png">

De prestatie van Youtube is erg laag. Maarliefst 36%. En dan nog niet te hebben over al de andere factoren ernaast in het oranje, dat je niet zou verwachten voor een website als Youtube. 

<img width="954" alt="Schermafbeelding 2023-04-20 om 16 48 54" src="https://user-images.githubusercontent.com/112857444/233427727-ef689937-0c4b-48f9-99bb-062cc21d9dd3.png">


## Largest Contentful Paint (LCP)

<strong>Wat is het?:</strong>
<br>
LCP meet de laadssnelheid van de pagina en laat zien wat en welk element is ingeladen op de pagina in sec. door een handige tijdlijn. Voor de beste gebruiksvriendelijkheid is het het best om te streven naar 2.5s sec of minder.  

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

<br>






