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

## Aanvulling: "Jullie systemen nu" en "Overstappen"
Alle bestaande vragen blijven staan. Er zijn twee nieuwe blokken bijgekomen.

**Doel:** uitzoeken of eigenaren Eyes Up liever als **extra bovenop hun huidige kassa** willen (strategie B), of dat ze willen **overstappen** naar een systeem waar het standaard in zit (strategie A/C). Daarnaast: hoe sterk concurrenten met alles in één systeem (zoals Tebi) zijn, en hoe hoog de drempel is om over te stappen (contract, opnieuw leren, alles al gekoppeld).

**Jullie systemen nu** (na "Jouw zaak", vóór "Bestelfouten nu"), verdeeld over 2 schermen:
- Welke onderdelen zitten in hetzelfde systeem als de kassa? Meerdere keuzes; "Niets, alleen de kassa" en "Weet ik niet" sluiten de andere keuzes uit. *Verplicht.*
- Hoe is dat geregeld? Eén leverancier ("zoals Tebi of Lightspeed", de enige merknamen, alleen als voorbeeld) / losse apps gekoppeld / niet gekoppeld / weet ik niet. *Verplicht.*
- Tevredenheid over de kassa 1–5, plus optioneel "Wat irriteert je het meest?"
- Hoe lang al met dit systeem, en zit je vast aan een contract.

**Overstappen** (na "Hoe wil je betalen?"), verdeeld over 2 schermen:
- Wat zou je het liefst willen: extra bovenop de kassa / overstappen / wachten op je eigen leverancier / geen interesse. *Verplicht.*
- Een vervolgvraag die verandert met het antwoord, zonder dat de pagina herlaadt: waarom houden (meerdere keuzes, verplicht) · wat trekt je over de streep (meerdere keuzes, verplicht) · welke leverancier (open, optioneel) · waarom niet (open, optioneel). Met de terugknop blijven de antwoorden staan.
- Grootste reden om NIET over te stappen (open, optioneel).
- Hoe belangrijk is koppelen met reserveringen of andere systemen. *Verplicht.*

**Bericht:** alle nieuwe antwoorden staan met korte labels in WhatsApp, "Kopieer" en e-mail, bijvoorbeeld "Systeem: Alles één leverancier · Overstap: extra bovenop kassa · Reden houden: Contract, Opnieuw leren".
**Tijd:** nu 12 stappen, ± 5 minuten (de teller op het startscherm is aangepast). Getest op iPhone 13-formaat: alle vier de vertakkingen, de controle op verplichte velden en het volledige bericht.
