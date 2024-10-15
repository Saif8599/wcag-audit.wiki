# Cz.nl

Voor deeltaak WCAG Audit ga ik de website van [Cz](https://www.cz.nl/) testen op basis van toegankelijkheid.

![image](https://github.com/user-attachments/assets/fad843ce-15b7-4f55-a6ce-63fb5d9fc400)

![image](https://github.com/user-attachments/assets/73f706c1-edc7-4dc1-9479-39e493d44232)

## Lighthouse test 
### Goedgekeurde audits : 

| **Audit** | **Uitleg** |
|-----------|-----------------|
| **[aria-*] attributes match their roles** | ARIA-attributen passen goed bij het element waarvoor ze zijn bedoeld, wat ervoor zorgt dat screen readers ze goed begrijpen. |
| **[aria-hidden="true"] is not present on the document `<body>`** | De hele pagina is toegankelijk voor screen readers, wat betekent dat er geen inhoud wordt verborgen. |
| **[role]s have all required [aria-*] attributes** | Alle elementen met een rol hebben de juiste ARIA-attributen om goed samen te werken met assistieve technologie. |
| **[aria-*] attributes have valid values** | De waarden van ARIA-attributen zijn correct en functioneel, wat betekent dat ze goed werken. |
| **[aria-*] attributes are valid and not misspelled** | ARIA-attributen bevatten geen spelfouten, waardoor ze correct worden geïnterpreteerd door screen readers. |
| **Image elements have [alt] attributes** | Afbeeldingen hebben alternatieve tekst die beschrijft wat erop staat, wat essentieel is voor toegankelijkheid. |
| **[user-scalable="no"] is not used in the `<meta name="viewport">` element and the [maximum-scale] attribute is not less than 5.** | Gebruikers kunnen de pagina vrij in- en uitzoomen, zonder beperkingen, wat belangrijk is voor toegankelijkheid. |
| **button, link, and menuitem elements have accessible names** | Knoppen, links en menu-items hebben duidelijke namen voor screen readers, zodat de functies ervan bekend zijn. |
| **ARIA attributes are used as specified for the element's role** | ARIA-attributen worden op de juiste manier gebruikt voor hun specifieke rol op de pagina. |
| **[aria-hidden="true"] elements do not contain focusable descendents** | Verborgen elementen bevatten geen interactieve onderdelen die per ongeluk door gebruikers kunnen worden bereikt. |
| **Elements use only permitted ARIA attributes** | Alleen toegestane ARIA-attributen worden gebruikt, waardoor fouten worden vermeden. |
| **[role] values are valid** | De waarden die zijn ingesteld voor het `role`-attribuut zijn correct en helpen de toegankelijkheid. |
| **Document has a `<title>` element** | De pagina heeft een titel, wat essentieel is voor de navigatie en identificatie van de pagina in de browser. |
| **`<frame>` or `<iframe>` elements have a title** | Alle frames en iframes hebben een titel die hun inhoud beschrijft, zodat ze toegankelijk zijn voor screen readers. |
| **`<html>` element has a [lang] attribute** | De taal van de pagina is aangegeven, zodat screen readers weten in welke taal de inhoud is geschreven. |
| **`<html>` element has a valid value for its [lang] attribute** | De opgegeven taal is geldig en correct, wat belangrijk is voor de leesbaarheid met assistieve technologie. |
| **Links have a discernible name** | Links hebben duidelijke namen, zodat gebruikers begrijpen waar de link hen naartoe brengt. |
| **Lists contain only `<li>` elements and script supporting elements (`<script>` and `<template>`)** | Lijsten bevatten alleen lijstitems, waardoor ze correct zijn gestructureerd. |
| **List items (`<li>`) are contained within `<ul>`, `<ol>`, or `<menu>` parent elements** | Alle lijstitems zijn goed georganiseerd in hun respectieve lijsten, wat zorgt voor een goede structuur. |
| **No element has a [tabindex] value greater than 0** | De volgorde van toetsenbordnavigatie blijft logisch en gebruiksvriendelijk zonder onnodige `tabindex` waarden. |
| **Touch targets have sufficient size and spacing** | Aanraakbare elementen zijn groot genoeg en hebben voldoende ruimte, waardoor ze gemakkelijk te gebruiken zijn op touchscreens. |
| **Heading elements appear in a sequentially-descending order** | De koppen op de pagina volgen een logische volgorde, wat helpt bij het navigeren door de inhoud. |
| **Skip links are focusable** | Skip links zijn toegankelijk via het toetsenbord, waardoor gebruikers snel naar de belangrijkste inhoud kunnen springen. |
| **Uses ARIA roles only on compatible elements** | ARIA-rollen worden alleen toegepast op elementen waarvoor ze geschikt zijn. |
| **Deprecated ARIA roles were not used** | Er zijn geen verouderde ARIA-rollen gebruikt, wat helpt bij moderne toegankelijkheid. |
| **Image elements do not have [alt] attributes that are redundant text.** | Afbeeldingen hebben geen onnodige `alt`-teksten, wat zorgt voor een efficiënte gebruikerservaring met screen readers. |

### Afgekeurde audits :

1. Buttons do not have an accessible name

![image](https://github.com/user-attachments/assets/47cbc1ab-245f-44b7-9f25-f19bc4e6e53e)

Probleem: De knoppen op de website missen een naam die door screen readers wordt gebruikt om aan te geven wat de knop doet.

Oplossing: Voeg een aria-label attribuut toe aan knoppen zonder tekst.


2. Form elements do not have associated labels

![image](https://github.com/user-attachments/assets/05628c09-cc85-4562-abfc-cd1458568a10)

Probleem: Form elementen zoals tekstvelden missen een gekoppeld label, waardoor het onduidelijk is wat er in een bepaald veld moet worden ingevoerd.

Oplossing: Koppel het formulieritem aan een label met behulp van het for attribuut.


3. Background and foreground colors do not have a sufficient contrast ratio.

![image](https://github.com/user-attachments/assets/f1c4860f-8cc4-4d87-a9d9-1ff6025249e5)

Probleem: De kleuren van de achtergrond en tekst hebben niet genoeg contrast, waardoor ze moeilijk leesbaar zijn voor mensen.

Oplossing: De kleuren op contrast laten checken op [contrastchecker](https://webaim.org/resources/contrastchecker/).

## Handmatige tests

### Keyboard Test

1. Volgorde: De focus begint bovenaan de pagina en volgt een logische volgorde wanneer de Tab-toets wordt gebruikt.

2. Navigatie: Door het indrukken van de Tab-toets beweeg je soepel naar het volgende interactieve element op de pagina.

3. Interactieve content: Het toevoegen van een tabindex aan niet-interactieve elementen zoals headings vertraagt toetsenbordgebruikers en biedt geen extra voordeel voor screen reader gebruikers. Screen readers herkennen en lezen deze elementen al zonder de tabindex.

### Screen reader

1. Afbeeldingen: Sommige decoratieve afbeeldingen missen een lege alt-tekst (alt=""), waardoor ze niet door de screen reader worden opgelezen.

2. Knoppen en formuliervelden: Verschillende knoppen en formulieronderdelen hebben geen duidelijke labels, wat verwarrend kan zijn voor screen reader-gebruikers.

3. Informatievolgorde: De informatie op de website wordt in de juiste volgorde gelezen door de screen reader.

4. Navigatie: Alle inhoud op de website is toegankelijk.

### Interactive elements & Headings and landmarks

1. Interactiviteit van elementen: De interactieve elementen, zoals links en knoppen, zijn niet altijd goed te onderscheiden van niet-interactieve elementen. Dit maakt het moeilijk voor gebruikers om te zien welke elementen klikbaar zijn.

![image](https://github.com/user-attachments/assets/ca5b16d0-f7cb-46ce-bb4f-2170a940620a)

2. Hoofding- en landmark-structuur: De website maakt weinig gebruik van een duidelijke h1-h6 hiërarchie. Landmark-elementen zoals <main> en <nav> worden echter goed toegepast, wat zorgt voor efficiënte navigatie voor screen reader-gebruikers.

![image](https://github.com/user-attachments/assets/c32426d6-80bd-4425-9f11-aac8f22db838)
