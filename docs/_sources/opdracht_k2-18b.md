# Opdracht biosignatures op K2-18b

## Inleiding

K2-18b draait op ongeveer 124 lichtjaar van ons om een koele dwergster. De planeet is bijna negen keer zo zwaar als de aarde: te groot voor een rotsplaneet, te klein voor een gasreus. Sommige onderzoekers denken dat er onder een dikke waterstofatmosfeer een oceaan van vloeibaar water ligt. Of deze planeet geschikt is voor leven, onderzoeken wetenschappers aan de hand van drie dingen:

- de effectieve zonneflux;
- de atmosfeer en de abiotische factoren;
- mogelijke biosignatures.

In deze opdracht ga je twee dingen doen:

1. berekenen of K2-18b in de bewoonbare zone van zijn ster ligt;
2. onderzoeken hoe spectroscopie en de James Webb Space Telescope kunnen helpen om daar biosignatures aan te tonen.

## Rolverdeling en werkwijze

In jullie groep zitten leerlingen uit beide expertgroepen. Verdeel deze vijf rollen. Iedereen werkt zijn eigen deel uit en levert dat aan de groep.

1. **Rekenaar** (Straling) — sectie 1: de bewoonbare zone.
2. **Spectroscopist** (Straling) — sectie 2, de onderdelen a en c.
3. **Chemicus** (Lab) — sectie 2, onderdeel b.
4. **Missiespecialist** — sectie 3.
5. **AI-checker** — sectie 4.

Zijn jullie met vier, dan neemt de rekenaar de AI-check erbij; dat is de kortste rol.

Onderdeel d (gunstige en ongunstige factoren) doen jullie samen, en de conclusie ook. Daar heb je beide expertises voor nodig.

Leg je eigen deel zo uit aan de rest dat zij het kunnen verdedigen: bij de presentatie kan elke vraag aan elk groepslid gesteld worden.

Jullie hebben twee lesuren om te werken. In les 3 presenteren jullie. Een werkbare indeling:

| Wanneer | Wat |
| --- | --- |
| Les 1, eerste helft | ieder werkt zijn eigen onderdeel uit |
| Les 1, tweede helft | aan elkaar uitleggen; samen de factoren en de conclusie |
| Les 2, eerste helft | dia's maken en de AI-check afronden |
| Les 2, tweede helft | presenteren oefenen zonder aantekeningen |
| Les 3 | de presentaties |

## 1. De Bewoonbare Zone van K2-18b

De bewoonbare zone is het gebied rond een ster waar vloeibaar water op het oppervlak van een planeet kan bestaan. De grenzen leg je vast met de effectieve zonneflux $S_{eff}$: aan de binnenrand geldt $S_{eff} = 1{,}1$ en aan de buitenrand $S_{eff} = 0{,}53$.

De afstand tot de ster die bij een bepaalde waarde van $S_{eff}$ hoort, bereken je met:

$$ d = \sqrt{\frac{L_{ster}}{L_{zon} \cdot S_{eff}}} $$

Hierin is:

- $d$ de afstand tot de ster in astronomische eenheden (AE);
- $L_{ster}$ de lichtkracht van de ster;
- $L_{zon}$ de lichtkracht van de zon;
- $S_{eff}$ de effectieve zonneflux.

Zoek de lichtkracht van de ster zelf op in de [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu). Twee dingen om op te letten: de lichtkracht staat er als $\log_{10}(L_{ster}/L_{zon})$, dus je moet terugrekenen. En er staan meerdere bronnen in de tabel, met verschillende waarden. Kies er één en vermeld welke.

1. Bereken de binnenrand en de buitenrand van de bewoonbare zone van K2-18.
2. Zoek de werkelijke afstand van K2-18b tot zijn ster op.
3. Vergelijk beide en bepaal of de planeet binnen de bewoonbare zone ligt.
4. Geef aan wat dit betekent voor vloeibaar water en voor leven.

De bewoonbare zone gaat over vloeibaar water op een vast oppervlak. Leg uit waarom dat bij K2-18b lastig is.

## 2. Spectroscopie en Biosignatures

### a. Spectroscopie

Hoe kunnen astronomen vaststellen welke elementen en moleculen in de atmosfeer van een exoplaneet zitten?

### b. Biosignatures

Zoek op welke moleculen JWST in de atmosfeer van K2-18b heeft aangetoond. Één daarvan geldt als mogelijke biosignature. Waar komt die stof op aarde vandaan, en waarom is dat bijzonder?

Noem bij elke stof die je als biosignature opvoert ook één manier waarop die stof zónder leven kan ontstaan.

### c. Absorptielijnen

Zoek op bij welke golflengten JWST de moleculen uit onderdeel b kan waarnemen.

### d. Factoren voor en tegen leven

Onderzoek welke factoren op K2-18b gunstig en welke ongunstig zijn voor leven. Betrek daarbij in ieder geval:

- de straling van de ster en de afstand tot die ster;
- de temperatuur en de druk onder een dikke waterstofatmosfeer;
- de vraag of er een oppervlak is waar water op kan liggen;
- energiebronnen voor leven (fotosynthese, chemosynthese).

## 3. Hoe zeker is die aanwijzing?

De mogelijke biosignature uit onderdeel b is wereldnieuws geweest, maar lang niet iedereen is overtuigd.

### a. De twijfel

Andere onderzoekers hebben dezelfde gegevens opnieuw bekeken en vonden geen overtuigend bewijs. Zoek op welk bezwaar zij noemen.

### b. Je eigen oordeel

Welke waarneming zou jou wél overtuigen dat er leven is op K2-18b? Noem één concreet voorbeeld en leg uit waarom.

### c. Het vervolgonderzoek

Welk onderzoek aan K2-18b staat de komende jaren op de planning, en met welke telescoop of missie gaat dat gebeuren? Beschrijf wat daarmee beantwoord kan worden, en welke vraag daarna nog openblijft.

### d. Wat zouden jullie meten?

Stel dat jullie zelf mogen bepalen wat er aan K2-18b onderzocht wordt, met een telescoop of met een missie als die ooit mogelijk wordt. Wat zouden jullie meten, met wat voor instrument, en waarom juist dat?

Noem één meting die de vraag naar leven echt verder helpt. Zeg erbij wat je uit de uitkomst wél kunt concluderen, en wat niet.

## 4. AI-check

Een chatbot beantwoordt deze opdracht in een paar seconden. Dat mag je gebruiken, op één voorwaarde: je controleert het.

### a. Bedenk je eigen prompts

Schrijf zelf twee prompts voor een chatbot over jullie doelwit. Bewaar ze letterlijk, met de antwoorden erbij.

Een bruikbare prompt lokt beweringen uit die je kunt nalopen: getallen, jaartallen, namen van instrumenten, uitspraken over wat er al gemeten is. "Vertel eens iets over dit object" levert dat niet op; daar krijg je een verhaal op terug waar niets aan te controleren valt.

Levert je prompt niets controleerbaars op, stel hem dan scherper en lever beide versies in.

### b. Zoek de controleerbare beweringen

Streep in die antwoorden alles aan wat je kunt natrekken: getallen, jaartallen, namen van instrumenten en missies, en uitspraken over wat er al gemeten is. Kies er minstens drie uit.

### c. Controleer ze

Zoek die beweringen na in minstens twee bronnen:

- de **NASA Exoplanet Archive** (exoplanetarchive.ipac.caltech.edu): massa, straal, afstand tot de ster en de ontdekkingsmethode;
- de missiepagina van **NASA** (science.nasa.gov) of **ESA** (esa.int) van de telescoop of missie die genoemd wordt;
- een persbericht van het onderzoeksinstituut dat de meting heeft gedaan.

Noteer per bewering: klopt, klopt niet, of valt niet na te gaan. Schrijf bij "klopt niet" op wat er wel klopt en waar je dat gevonden hebt.

### d. Let hier speciaal op

Een chatbot zegt zelden "dat weten we niet" of "dat kan niet". Let dus op:

- een **schatting of een model** dat als meting wordt gepresenteerd;
- een **jaartal van een missie** dat achterhaald is;
- een **aanwijzing** die als ontdekking wordt gepresenteerd.

Kom je geen enkele onjuistheid tegen, kijk dan ook naar wat het antwoord wegláát.

## Product

Maak een PowerPoint-presentatie van 4 tot 6 dia's met daarin:

1. een introductie van K2-18b;
2. de berekening van de bewoonbare zone en de vergelijking met de werkelijke afstand;
3. spectroscopie en de gevonden moleculen;
4. gunstige en ongunstige factoren voor leven;
5. waarom die vondst omstreden is en wat er in de toekomst onderzocht gaat worden, en jullie eigen voorstel voor een meting;
6. je conclusie over de bewoonbaarheid van K2-18b.

Lever daarnaast je AI-check in: je prompts met de antwoorden erbij, de beweringen die je gecontroleerd hebt en je conclusie per bewering. Eén A4 is genoeg.

Je presenteert uit je hoofd. De dia's zijn je houvast, aantekeningen gebruik je niet. Elke vraag kan aan elk groepslid gesteld worden.

Veel succes!
