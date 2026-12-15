# Eigenarentest V3 (viability ronde 1) – wat is er veranderd en waarom

V2 is niet overschreven (`eigenarentest_V2_index.html` = de versie die tot nu toe live stond). Er was nog niets verstuurd, dus alles mocht veranderen.

## Visuals
- De twee afbeeldingen zijn nu screenshots van de nieuwste demo (branch `claude/focused-turing-xd3rg4`), met demodata (tafel 12, geen echte namen):
  1. **"1. Hij hoort de bestelling"**: het luisterscherm met de gehoorde bestelling als tegels (gyoza met allergie, bavette, cola).
  2. **"2. Jij tikt ✓ of ✗ en verstuurt"**: de bon met de allergie-waarschuwing (gluten), elk item met ✓ of ✗, klaar om te versturen.
- In de demo staan ✓ en ✗ op de bon, niet op het luisterscherm. Daarom laat plaatje 2 de vinkjes zien. Tik op een plaatje om het groot te zien.
- *Waarom:* zo laten de plaatjes zien wat het product nu echt doet: de bediening houdt de controle.

## Inhoud
| Wat | Waarom (pitchfeedback) |
|---|---|
| Jouw zaak: **"Wat voor zaak?"** (beachclub, restaurant, café/bar, hotel, catering/events, anders) | Niche bepalen, en laten zien dat het om meer gaat dan de beachclub |
| Jouw zaak: **"Welk kassasysteem gebruiken jullie?"** (open veld) | Add-on op de kassa en zicht op concurrenten |
| Jouw zaak: **"Hoeveel nieuw bedieningspersoneel per jaar/seizoen?"** (optioneel) | Personeelsverloop is een belangrijke reden om te kopen |
| Eis toegevoegd: **"Ik kan elk item met ✓ of ✗ checken voordat het naar de keuken gaat"** | Sluit aan op de nieuwe demo. "Minstens 95% goed" blijft een eis en staat nergens als belofte |
| Prijs: volledige **Van Westendorp** (4 vragen), te goedkoop staat nu eerst. Controle: te goedkoop ≤ koopje ≤ duur ≤ te duur | Een complete prijsanalyse (alle vier de prijspunten) |
| Na de open prijsvragen, op een eigen scherm: **"€25–40 per handheld per maand?"** Ja/Misschien/Nee + waarom (optioneel) | Prijs per handheld toetsen, zonder dat dit bedrag de open antwoorden beïnvloedt |
| **"Wat is je grootste twijfel over Eyes Up?"** (optioneel) | Bezwaren en citaten van eigenaren |
| Afsluiting: eerste optie is nu **"Ik wil een gratis pilot van een paar diensten in mijn zaak"** | Duidelijke vervolgstap (pilot/CTA) |
| Toestemming: extra vinkje **"Kik mag mijn antwoorden anoniem citeren"** (optioneel) + "Onderzoeksnummer: [n.v.t.]" | Citaten van eigenaren mogen gebruiken. Ruimte voor het nummer van het Research Center |

## Techniek
- "Jouw zaak" is verdeeld over twee schermen, zodat het kort blijft. Voortgangsbalk bovenaan, ± 4 minuten.
- Alle nieuwe antwoorden komen mee in het WhatsApp-bericht, in "Kopieer mijn antwoorden" en in de e-mail.
- "Vul nog even alles in" controleert alleen de verplichte velden. Nieuw personeel, de €25–40-vraag en de grootste twijfel zijn optioneel.
- Getest op iPhone-formaat (Chromium met iPhone 13-emulatie): de hele test ingevuld, met alle controles en het volledige bericht. Nog niet getest in echte Safari.
- WhatsApp-nummer: `waNr` in de pagina (zie `var C={…}`).
