# WCAG Audit Blokker
Ik voer de toegankelijkheidstests uit op https://www.blokker.nl/

<img src="https://user-images.githubusercontent.com/43402897/197490948-1fe8890d-fc22-4872-a2ac-b5075eda5a88.png" width="500">

## Lighthouse
<img src="https://user-images.githubusercontent.com/43402897/197492783-b5a40202-d822-4388-90c9-ea25f6f9d0db.png" width="500">

### Bevindingen
Fout:
* Elements with an ARIA `[role]` that require children to contain a specific `[role]` are missing some or all of those required children.
   * Zonder de juiste ARIA `[role]` kan de beoogde toegankelijkheids functie niet uitgevoerd worden.
   * Zorg dat elements de juiste ARIA `[role]` hebben voor children elements.

* `[aria-hidden="true"]` elements contain focusable descendents.
   * `[aria-hidden="true"]` zorgt ervoor dat het element en child nodes niet toegankelijk zijn voor screen readers en andere toegankelijkheidstools.
   * Dit kan voorkomen worden door gebruik van `tabindex="-1"`, `disabled` of via styling met `display:none`.

* `[user-scalable="no"]` is used in the `<meta name="viewport">` element or the `[maximum-scale]` attribute is less than 5.
   * `[user-scalable="no"]` zorgt ervoor dat gebruikers niet kunnen inzoomen.
   * Verwijder `[user-scalable="no"]` uit de `<meta name="viewport">` tag. 

* Background and foreground colors do not have a sufficient contrast ratio.
   * Tekst kan lastig te zien zijn als er niet genoeg contrast aanwezig is.
   * Zorg voor een 4.5:1 contrast ratio voor kleine tekst en 3:1 voor grote tekst

* Links do not have a discernible name.
   * Link tekst en alt tekst bij images moet te lezen zijn voor screen readers, mag geen duplicate label hebben en moet focusable zijn.
   * Zorg dat alle links en focus kunnen hebben. Ook mag de link tekst niet hidden zijn (`display:none`).

* Heading elements are not in a sequentially-descending order
   * Heading elements moeten in de juiste volgorde gebruikt worden.
   * Zorg dat een `H1` wordt opgevolgd door een `H2` en niet een `H3`. Maak ook geen gebruik van heading tags als de tekst niet echt een heading is.

***

## Handmatige test
De volgende tests zijn handmatig uitgevoerd.

### Keyboard
* Niet alle elementen hebben een duidelijke outline. Het is niet altijd duidelijk waar de focus precies ligt, omdat er geen outline aanwezig is.
* De dropdown voor categorieen werkt niet met tab. Het is niet mogelijk om dit menu te openen met tab.

### Screenreader
* Niet alle links bevatten een beschrijving.
* Niet alle images bevatten een beschrijving.

### Interactieve elements
* Enkele elementen bevatten geen on hover of andere hint dat het element interactief is.

### Headings & landmarks
* Er wordt gebruik gemaakt van `<main>` en `<nav>` elementen.
* Er wordt gebruik gemaakt van `<h2>` maar niet van `<h1>`. Niet alle headers worden op goede volgorde gebruikt, er worden nummers overgeslagen. 