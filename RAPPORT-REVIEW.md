# Review Duurzaamheidsprofiel-rapport (PDF)

Getoetst: 3 rapporten van 28-11-2026 (Amersfoort 2004/label A/2-onder-1-kap · Hilversum 1976/label C/rijwoning · Nijkerkerveen 1996/label A/vrijstaand).
De rapporten worden gegenereerd door `duurzaamheidsprofiel.hypotheekbond.nl` (`POST /a/pdf` → `/a/download/<token>`). Correcties moeten daar in de broncode/templates.

## 1. Kritiek: berekening niet woningspecifiek

De maatregelentabel (p. 3) is in alle drie de rapporten **exact gelijk**: zelfde rendement, besparing en investering. Dat geldt ook bij 162 vs 191 m², rijwoning vs vrijstaand en label A vs C. Alleen de iconen (mogelijk/aanwezig) verschillen.
Het rapport zegt zelf: "een vrijstaande woning heeft meer buitenmuren en glas dan een tussenwoning". De cijfers spreken dat tegen.

| Maatregel | Rendement | Besparing p.j. | Investering |
|---|---|---|---|
| HR++ glas ipv enkel glas | 9% | € 380 | € 4.235 |
| Isolatie schuine dak | 10% | € 500 | € 5.215 |
| Isolatie spouwmuur | 42% | € 400 | € 400 |
| Isolatie vloer bgg | 8% | € 170 | € 2.035 |
| Hybride warmtepomp | 10% - 15% | € 625 | € 4.075 - € 6.175 |
| Zonnepanelen - 10 stuks | 6% | € 680 - € 230 | € 3.900 |

**Actie:** controleren of oppervlakte, woningtype en bouwjaar wel in de berekening gaan (of dat er een vaste default-set wordt gebruikt).

## 1b. Kritiek: appartementen krijgen toch een rapport

Haagdijk 146, Breda (2011, 89 m², type "Appartement") kreeg een volledig rapport met dezelfde tabel. Volgens de bouwbesluit-database hoort hier de appartement/VvE-melding te staan. In BAG telt het pand 3 verblijfsobjecten.

Darthuizerberg 1, Amersfoort ("Hoekhuis", label B, 197 m²) kreeg ook een volledig rapport met dezelfde tabel. In BAG staat het als **kantoorfunctie**. Volgens de database hoort hier de melding voor een zakelijk pand te staan.

## 2. Rekenfouten / inconsistenties

- **Spouwmuur:** € 400 besparing op € 400 investering = 100%, niet 42%. Alle andere rendementen zijn besparing ÷ investering.
- **Zonnepanelen:** de range staat omgekeerd ("€ 680 - € 230"; moet zijn "€ 230 - € 680"). Rendement 6% hoort alleen bij € 230. Bij € 680 is het circa 17%. Beter: "6% - 17%".
- **Max. extra leenruimte bij koop:** volgens p. 2 is dat "tot € 50.000 voor de meest energiezuinige woningen". In de tabel op p. 6 is het maximaal € 40.000 (A++++), met de voetnoot "geen extra ruimte meer voor A++++ met energieprestatiegarantie". Dat is tegenstrijdig. Bedragen toetsen aan de actuele Tijdelijke regeling hypothecair krediet.
- **Verwijzing:** in de VvE-toelichting staat "Energiebespaarlening (zie pagina 5)". Die staat op pagina 4.

## 3. Tekstfouten

| Pagina | Staat er | Moet zijn |
|---|---|---|
| 1 | "geld lenen voor het zuiniger maken je woning" | "… zuiniger maken van je woning" |
| 1 | "tot 106% boven de marktwaarde" | "tot 106% van de marktwaarde" (inhoudelijke fout) |
| 3 | "wat miscchien al is gedaan" | "misschien" |
| 5 | "Voor woningen van 2 jaar geldt …" | "Voor woningen ouder dan 2 jaar …" |
| 2 | "Voor de normen vanaf 2024 …" / "vanaf 2024" | actualiseren (rapport is van 2026) |

## 4. AFM-/compliance-risico's ⚠️

| Claim | Risico |
|---|---|
| "Deze [adviseur] is onafhankelijk" (p. 1) | "Onafhankelijk" is een beschermde aanduiding (art. 86b Wft). Niet elke adviseur die het rapport doorgeeft, voldoet daaraan. Bovendien downloadt de consument het rapport zelf; er is dan geen adviseur. **Hoog risico.** |
| "Je krijgt dit Duurzaamheidsprofiel van je financieel adviseur" | Feitelijk onjuist bij download via de website. |
| "Rendement … vaak flink hoger dan de spaarrente" | Dit vergelijkt een consumptieve investering met sparen, zonder voorbehoud. Kan misleidend zijn. |
| "De besparing … is vaak hoger dan de extra hypotheeklasten" / "direct meer waard" | Dit zijn ongekwalificeerde voordeelclaims zonder risicovermelding (rente, energieprijs, terugleverkosten). |
| Gasprijs € 1,43/m³ "als verwachting t/m 2040" | Dit is een prognose zonder bron. Bron en datum vermelden. |
| Bedragen Warmtefonds, ISDE en leennormen | Die veranderen jaarlijks. Peildatum vermelden en per release toetsen. |

## 5. Aanbevolen volgorde

1. Rekenmodel woningspecifiek maken (punt 1) en spouwmuur-/zonnepanelenberekening fixen.
2. AFM-teksten aanpassen (punt 4), vooral "onafhankelijk".
3. Leennormtabel en p. 2-tekst gelijktrekken met de actuele regeling.
4. Tekstcorrecties.

## Opgelost in de eigen generator (`/rapport/`)

- Statussen komen per bouwperiode uit de database `Database_bouwbesluit_duurzaamheidsprofiel.xlsx`.
- De bedragen worden binnen de bandbreedte van de database geschaald op oppervlakte en woningtype. Het rendement is overal besparing ÷ investering.
- Een onbekend adres of een pand dat nog niet is opgeleverd (BAG-status) geeft de algemene melding met oorzaken.
- Het woningtype wordt herkend uit aangrenzende woonpanden: tussenwoning, hoekwoning, 2-onder-1-kap of vrijstaand.
- Appartementen (meer dan 1 verblijfsobject in het pand) en zakelijke panden (geen woonfunctie) krijgen de melding uit de database.
- Alle tekstfouten en AFM-claims uit dit document zijn aangepast.
- Leennormtabel bijgewerkt naar de normen 2027 (Consumentenbond, nov 2026): A++++ is € 30.000 extra bij aankoop, A++++ met energieprestatiegarantie € 40.000. Het oude rapport noemde € 40.000 voor A++++, met een onjuiste voetnoot.
- Blok "Nieuw in 2027" toegevoegd (NHG, Voorwaarden en normen 2027): standaard € 20.000 voor verduurzamen bij label E/F/G, NHG-grens € 500.000 / € 530.000, en funderingsrisico.
- Kosten en besparingen per woningtype volgens Milieu Centraal (nov 2026).
