# Opdracht biosignatures op TRAPPIST-1e

## Inleiding

TRAPPIST-1e is een planeet ter grootte van de aarde die om de koele dwergster TRAPPIST-1 draait, op ongeveer 40 lichtjaar van ons. Het stelsel bevat zeven planeten; TRAPPIST-1e lijkt daarvan het meest op de aarde. Of deze planeet geschikt is voor leven, onderzoeken wetenschappers aan de hand van drie dingen:

- de effectieve zonneflux;
- de atmosfeer en de abiotische factoren;
- mogelijke biosignatures.

In deze opdracht ga je twee dingen doen:

1. berekenen of TRAPPIST-1e in de bewoonbare zone van zijn ster ligt;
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

## 1. De Bewoonbare Zone van TRAPPIST-1e

De bewoonbare zone is het gebied rond een ster waar vloeibaar water op het oppervlak van een planeet kan bestaan. De grenzen leg je vast met de effectieve zonneflux $S_{eff}$: aan de binnenrand geldt $S_{eff} = 1{,}1$ en aan de buitenrand $S_{eff} = 0{,}53$.

De afstand tot de ster die bij een bepaalde waarde van $S_{eff}$ hoort, bereken je met:

$$ d = \sqrt{\frac{L_{ster}}{L_{zon} \cdot S_{eff}}} $$

Hierin is:

- $d$ de afstand tot de ster in astronomische eenheden (AE);
- $L_{ster}$ de lichtkracht van de ster;
- $L_{zon}$ de lichtkracht van de zon;
- $S_{eff}$ de effectieve zonneflux.

Zoek de lichtkracht van de ster zelf op in de [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu). Twee dingen om op te letten: de lichtkracht staat er als $\log_{10}(L_{ster}/L_{zon})$, dus je moet terugrekenen. En er staan meerdere bronnen in de tabel, met verschillende waarden. Kies er één en vermeld welke.

1. Bereken de binnenrand en de buitenrand van de bewoonbare zone van TRAPPIST-1.
2. Zoek de werkelijke afstand van TRAPPIST-1e tot zijn ster op.
3. Vergelijk beide en bepaal of de planeet binnen de bewoonbare zone ligt.
4. Geef aan wat dit betekent voor vloeibaar water en voor leven.

De bewoonbare zone van TRAPPIST-1 ligt veel dichter bij de ster dan die van de zon. Leg uit hoe dat komt.

## 2. Spectroscopie en Biosignatures

### a. Spectroscopie

Hoe kunnen astronomen vaststellen welke elementen en moleculen in de atmosfeer van een exoplaneet zitten?

### b. Biosignatures

Welke moleculen (zuurstof, methaan, waterdamp) zouden op leven kunnen wijzen, en waarom zijn juist die interessant?

Noem bij elke stof die je als biosignature opvoert ook één manier waarop die stof zónder leven kan ontstaan.

### c. Absorptielijnen

Zoek op bij welke golflengten JWST deze moleculen kan waarnemen.

### d. Factoren voor en tegen leven

Onderzoek welke factoren op TRAPPIST-1e gunstig en welke ongunstig zijn voor leven. Betrek daarbij in ieder geval:

- de straling van de ster: TRAPPIST-1 is een rode dwerg met felle uitbarstingen;
- gebonden rotatie (tidal locking): de planeet keert waarschijnlijk altijd dezelfde kant naar de ster;
- temperatuur en vloeibaar water;
- energiebronnen voor leven (fotosynthese, chemosynthese);
- de geologie.

## 3. James Webb Space Telescope (JWST)

TRAPPIST-1e schuift vanaf de aarde gezien regelmatig vóór zijn ster langs. Daardoor is transmissiespectroscopie hier mogelijk.

### a. Waarom JWST

Wat maakt JWST geschikt om de atmosfeer van zo'n kleine planeet te onderzoeken?

### b. De eerste metingen

JWST heeft TRAPPIST-1e inmiddels waargenomen. Zoek op wat die metingen tot nu toe hebben uitgesloten en wat nog onzeker is.

### c. Wat zou een vondst betekenen

Stel dat JWST methaan aantoont in de atmosfeer van TRAPPIST-1e. Waarom is dat op zichzelf nog geen bewijs van leven?

### d. Het vervolgonderzoek

Welk onderzoek aan TRAPPIST-1e staat de komende jaren op de planning, en met welke telescoop of missie gaat dat gebeuren? Beschrijf wat daarmee beantwoord kan worden, en welke vraag daarna nog openblijft.

### e. Wat zouden jullie meten?

Stel dat jullie zelf mogen bepalen wat er aan TRAPPIST-1e onderzocht wordt, met een telescoop of met een missie als die ooit mogelijk wordt. Wat zouden jullie meten, met wat voor instrument, en waarom juist dat?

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

1. een introductie van TRAPPIST-1e;
2. de berekening van de bewoonbare zone en de vergelijking met de werkelijke afstand;
3. spectroscopie en biosignatures;
4. gunstige en ongunstige factoren voor leven;
5. wat JWST hier kan meten en wat er in de toekomst onderzocht gaat worden, en jullie eigen voorstel voor een meting;
6. je conclusie over de bewoonbaarheid van TRAPPIST-1e.

Lever daarnaast je AI-check in: je prompts met de antwoorden erbij, de beweringen die je gecontroleerd hebt en je conclusie per bewering. Eén A4 is genoeg.

Je presenteert uit je hoofd. De dia's zijn je houvast, aantekeningen gebruik je niet. Elke vraag kan aan elk groepslid gesteld worden.

Veel succes!
