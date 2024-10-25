# WCAG Audit

## Inleiding
Ik de opdracht gekregen om een [WCAG](https://www.w3.org/TR/WCAG22/) (Web Content Accessibility Guidelines) Audit uit te voren op een door mij gekozen site. Ik heb gekozen voor de site van [A&E Lifestyle](https://www.aelifestyle.nl/), dit is de gym naar waar ik ga voor kickbox en fitness trainingen. 


Voor de opdracht ga ik 2 testen uitvoeren, een lighthouse test en een handmatige test. De bevindingen ga ik documenteren in deze wiki.

## TEST 1 Lighthouse test
Ik ben begonnen met het bekijken van de score: 

![Schermafbeelding 2024-10-17 223654](https://github.com/user-attachments/assets/4cc61ef9-407d-4574-b638-6fbdc73404a1)

### Positieve uitkomsten
1. [aria-*] attributes match their roles
1. [aria-hidden="true"] is not present on the document <body>
1. [role]s have all required [aria-*] attributes
1. [aria-*] attributes have valid values
1. [aria-*] attributes are valid and not misspelled
1. ARIA attributes are used as specified for the element's role
1. [aria-hidden="true"] elements do not contain focusable descendents
1. Elements use only permitted ARIA attributes
1. [role] values are valid
1. Background and foreground colors have a sufficient contrast ratio
1. Document has a <title> element
1. <frame> or <iframe> elements have a title
1. <html> element has a [lang] attribute
1. <html> element has a valid value for its [lang] attribute
1. Lists contain only 'li' elements and script supporting elements (**script** and **template**).
1. List items **(li)** are contained within **ul**, **ol** or **menu** parent elements
1. Touch targets have sufficient size and spacing.
1. Uses ARIA roles only on compatible elements
1. Deprecated ARIA roles were not used
1. Image elements do not have [alt] attributes that are redundant text.

**Paar uitkomsten:**
* <html> element has a [lang] attribute
Het html document heeft een lang attribute. We hieruit zien dat de browser weet welke taal de site is, dit is goed voor gebruikers die misschien een andere taal spreken, want tegenwoordig kan een browser de site ook voor je vertalen. 

* List items **(li)** are contained within **ul**, **ol** or **menu** parent elements
De code is met de correcte manier geschreven, door semantische code is de site ook meteen meer accessible voor mensen die het nodig hebben. De semantische code zorgt ervoor dat de browser de functies bv voor een screenreader goed kan gebruiken.

* Document has a <title> element
Het document heeft een titel. Gebruikers kunnen hierdoor al bij hun tab zien bij welke pagina ze zijn in de site, dus is het makkelijker te gebruiken als je werkt met meerdere tabs.

* <frame> or <iframe> elements have a title
De <iframe> tags hebben titel, dus dat betekent dat screenreader beter de informatie kunnen lezen die in een frame zit. Screenreader gebruiken de titel om te beschrijven wat er zit in een frame.

### Negatieve uitkomsten
1. Image elements do not have [alt] attributes
1. Links do not have a discernible name
1. [user-scalable="no"] is used in the <meta name="viewport"> element or the [maximum-scale] attribute is less than 5.
1. Heading elements are not in a sequentially-descending order

* Image elements do not have [alt] attributes
Dit houd in dat de [alt] attribuut in de img tag geen tekst heeft. De alt tekst is bedoelt voor screenreaders, zodat ze kunnen voorlezen voor bv blinde mensen wat de foto in de site laat zien, daarom is het ook belangrijk dat je een goed beschrijvende alt tekst verzint voor de image die je plaatst op de site.

* Links do not have a discernible name
Dit houd in dat een link niet duidelijk wordt weergegeven op de site, links moeten op de site en in de code goed geschreven worden. In plaats van  onmouseover(), mouseover(), hover(), onmouseout(), mouseout() kan er bv gebruik gemaakt worden van events zoals onfocus(), focus(), onblur() of blur().

* [user-scalable="no"] is used in the <meta name="viewport"> element or the [maximum-scale] attribute is less than 5.
Hier wordt bedoelt dat je of [user-scalable=no] hebt gedaan of [maximum-scale] onde de 5 hebt, in beide gevallen moet je het aanpassen. Gebruikers die slecht zien moeten kunnen zoomen in de site, als dit uit staat is het niet accessible voor hun.

* Heading elements are not in a sequentially-descending order
Hier wordt bedoelt dat je de heading elements op hun volgorde moet gebruiken, dus je moet niet van een h1 naar een h3 springen maar van een h1 naar een h2. Dit is zodat screenreaders de tekst goed kan lezen.

## Handmatig testen

Ik heb de website getest en heb een paar handmatige testen.
Ik heb een keyboard test gedaan tijdens het drukken van de tab skipt hij sommige containers. Hier (zie foto) skipt hij de fitness container en gaat hij direct naar de 2e.

![Schermafbeelding 2024-10-18 013414](https://github.com/user-attachments/assets/091d30dc-7f41-4495-b4fe-c542633a8f64)

Ik heb ook een kleurcontrast check gedaan de check gaf aan dat het goed was.

![Schermafbeelding 2024-10-25 103552](https://github.com/user-attachments/assets/06546238-82e1-4650-a47f-f06042c1cc80)


