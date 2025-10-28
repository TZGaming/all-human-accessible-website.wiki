# Accessibility
<img width="464" height="376" alt="image" src="https://github.com/user-attachments/assets/a4b09be2-b323-46fa-8a0b-7325c18ed6e0" />

Ik krijg 2 errors gerelateerd aan de de code:

* Buttons do not have an accessible name
* Links do not have a discernible name

Dit houdt in dat de buttons en links geen unieke namen hebben, ze hebben allemaal alleen "button" of "a". Geen unieke IDs dus.

## Passed audits
<img width="467" height="539" alt="image" src="https://github.com/user-attachments/assets/2496b9e7-074f-45ae-9536-18c3282a9efe" />

Voorbeelden van sommige elementen hier zijn bijvoorbeeld het title element, dat is de naam die je in het tabblad ziet boven in je browser. De headings houdt in dat je ze goed hebt gebruikt, dat h1 word gebruikt voor de titels en de rest daar onder gebruikt dan h2/h3/h4 etc.

## Manual check

1. Interactive controls are keyboard focusable
1. Interactive elements indicate their purpose and state
1. The page has a logical tab order
1. Visual order on the page follows DOM order
1. User focus is not accidentally trapped in a region
1. The user's focus is directed to new content added to the page
1. HTML5 landmark elements are used to improve navigation
1. Offscreen content is hidden from assistive technology
1. Custom controls have associated labels
1. Custom controls have ARIA roles

### Resultaten

1. De items worden correct geselecteerd met tab.
1. De klikbare items zetten de muis om in een pointer, ook hebben de klikbare items een kleine animatie om te indicaten dat de items klikbaar zijn.
1. Ja, de items op de website gaan op de goede volgorde bij tabben.
1. Alleen de items die klikbaar zijn worden geselecteerd bij tabben.
1. Alle elementen met links worden geselecteerd, de rest niet, want die hebben niets om je naartoe te lijden.
1. Ja, de website heeft een main section, en ook een header en een footer.
1. Ja, hetzelfde als hierboven.
1. Er zijn geen items die offscreen gaan, het grid met de items word kleiner op andere apparaten.
1. Elke boek card heeft z'n eigen ID ingesteld.
1. Niet van toepassing op mijn website.

## Oplossingen
Ik moet de buttons en a links allemaal aparte IDs en alts geven zodat ze goed worden onderscheden op een screenreader.

# Keyboard testing
Tabben werkt goed, en selecteert de items correct op volgorde. Ook als je met je muis over de items heen hovered, dan zie je dat klikbare items een animatie hebben dat het klikbaar er uit laat zien.

# Screenreader testing
Alle afbeeldingen hebben alt tekst. Ook komen alle items onder en naast elkaar met hulp van media queries, alleen wil ik het responsive design nog wat meer gaan finetunen.

# Interactive elements
Zoals ik al eerder zei, moet ik de buttons en links nog aparte IDs en alts geven. Als die er zijn dan zijn ze makkelijk te onderscheiden. Ook hebben de klikbare links allemaal een kleine scale animatie, en de cursor word een pointer als je er over heen hovered met je muis.

# Headings en landmarks
Alles is goed verdeeld, alle content staat netjes in de main section in de HTML. De header een footer staan daar buiten. Er word ook gebruik gemaakt van de h elementen, met verschillende groottes. De boek titels gebruiken h1 en de beschrijving in de boek-cards die gebruiken het standaard tekst formaat van details summary, zelf weet ik niet wat dat is, maar waarschijnlijk p.