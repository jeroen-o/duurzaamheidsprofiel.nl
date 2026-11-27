# duurzaamheidsprofiel.nl

Statische versie van www.duurzaamheidsprofiel.nl met een eigen rapportgenerator.

## Rapportgenerator: `/rapport/`
- Eén HTML-bestand zonder build-stap. Het staat via een iframe op de homepage en is ook los in te sluiten.
- Woninggegevens komen uit de openbare PDOK-API's (BAG en Locatieserver; geen sleutel nodig): adres, bouwjaar, oppervlakte, gebruiksdoel en aantal verblijfsobjecten. Het woningtype wordt afgeleid uit aangrenzende woonpanden. De bezoeker kan alles controleren en aanpassen.
- Statussen en bedragen komen uit `Database_bouwbesluit_duurzaamheidsprofiel.xlsx` en staan in het `CONFIG`-blok bovenaan `rapport/index.html`. Daar pas je ze aan.
- Het rapport opent in een nieuw venster (A4-opmaak) en kan worden opgeslagen als PDF of afgedrukt.
- De luchtfoto komt uit PDOK Luchtfoto (Beeldmateriaal Nederland).
- Velden vooraf invullen kan via `?postal_code=1234AB&house_number=1&house_number_addition=A`.

## Overig
- Review van de oude PDF-rapporten: `RAPPORT-REVIEW.md`.
- Voor het eigen domein op GitHub Pages: maak een `CNAME`-bestand aan met `www.duurzaamheidsprofiel.nl` en zet de DNS om.
