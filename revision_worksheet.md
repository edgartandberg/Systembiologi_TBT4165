# TBT4165 — Repetisjonsark

Rekonstruert fra prosjekt-notebookene i dette repoet (`Systembio prosjekt 3`, `Systembio_prosjekt_4`, `Systembio_prosjekt_5`) samt forelesningsoversikten (`oversikt forelesninger systembio.txt`). Prosjekt 1 og 2 finnes ikke i dette repoet — seksjonene under for disse er **rekonstruerte gjetninger** basert på temaene i Seksjon I (Nettverk) og datasettet `Lotr_network.txt`, som ligger ubrukt i repoet. Dette er altså ikke verifiserte originaloppgaver.

---

## Prosjekt 1 (gjettet) — Grunnleggende nettverksegenskaper

Sannsynlig tema: Forelesning 1–2 (adjacency-matriser, grad/konnektivitet, klustring). Sannsynligvis bygget rundt nettverket av karakterer fra Ringenes Herre (`Lotr_network.txt`).

1. Bygg (den vektede) adjacency-matrisen fra LOTR-karakterenes kantliste («edge list»).
2. Beregn konnektiviteten (graden) til hver node, samt nettverkets konnektivitetsfordeling.
3. Beregn gjennomsnittlig konnektivitet i nettverket.
4. Beregn klustringskoeffisienten til enkeltnoder og nettverkets gjennomsnittlige klustringskoeffisient.
5. Beregn nettverksavstanden mellom nodepar og nettverkets diameter.
6. Sammenlign det reelle nettverkets gradfordeling og klustring med en Erdős–Rényi (ER)-tilfeldig graf med tilsvarende antall noder/kanter — diskuter forskjellene.

## Prosjekt 2 (gjettet) — Nettverksmodeller, sentralitet, robusthet

Sannsynlig tema: Forelesning 3–6 (småverdens-/skalafrie modeller, sentralitet, robusthet, sykdomsnettverk).

1. Generer en Watts–Strogatz småverdensmodell og en Barabási–Albert (BA) skalafri modell; sammenlign gradfordeling og klustring med det reelle (LOTR-)nettverket.
2. Forklar preferensiell tilknytning («preferential attachment») i BA-modellen, og hvorfor mange biologiske/sosiale nettverk er skalafrie.
3. Beregn betweenness-sentralitet for alle noder; identifiser «bro»-noder/-kanter som kobler sammen ellers adskilte klustre.
4. Simuler nettverksdekomponering («peeling») / nodefjerning:
   - Tilfeldig nodefjerning (simulerer robustheten til et ER-lignende nettverk)
   - Målrettet fjerning av noder med høyest grad (simulerer sårbarheten til et skalafritt nettverk)
   - Plott og sammenlign robusthetskurver (f.eks. størrelsen på den største sammenhengende komponenten som funksjon av andel fjernede noder)
5. Diskuter gradkorrelasjoner / assortativitet i nettverket.
6. (Mulig utvidelse) Relater funnene til sykdomsnettverk / «human diseasome» hvis Prosjekt 2 nådde stoffet fra Forelesning 6.

---

## Prosjekt 3 [bekreftet] — Toy-modell og intro til *E. coli*-kjernemodellen (FBA)

### 1.1 Toy-metabolsk nettverk (8 reaksjoner R1–R8, 8 metabolitter A, B, C, D, E, ATP, ADP, Pi)

1. **(i)** Angi hvilke metabolitter som transporteres over cellegrensen, og i hvilken retning.
2. **(ii)** Skriv opp den støkiometriske matrisen **S** (med reaksjons-/metabolittrekkefølgen som gitt). Hvor mange frihetsgrader har dette reaksjonssystemet, og hva er dimensjonaliteten til løsningsrommet (nullrommet til **S**)?
3. **(iii)** Gitt en øvre fluksgrense for R1 på 10 mmol gTV⁻¹t⁻¹, hva er den maksimalt oppnåelige fluksen gjennom R8, og den tilhørende fluksfordelingen? Hva er netto ATP-produksjon (dvs. fluksen gjennom R7)? Implementer modellen i `cobrapy` og verifiser svaret ved å velge R8 som objektiv og maksimere fluksen gjennom den.
4. **(iv)** Det er vist at maksimering av ATP-utbytte i enkelte tilfeller er et realistisk cellulært mål. Gitt samme fluksgrense for R1 som i (iii), forklar og diskuter den maksimale oppnåelige netto ATP-produksjonen (fluksen gjennom R7). Verifiser svaret ved hjelp av `cobrapy`.
5. **(v)** Anta at fluksen gjennom R6 skal begrenses til null. Dette kan implementeres i den støkiometriske matrisen ved å legge til en ny rad i **S** der alle kolonneverdier er null bortsett fra kolonne 6, som er 1. Forklar hvorfor dette vil begrense fluksen gjennom R6 til null. Hva er dimensjonaliteten til den nye støkiometriske matrisen?

### 1.2 *Escherichia coli*-kjernemodellen

6. **(i)** Last ned `ecoli_core_model` fra Blackboard og les inn modellen med funksjonen `read_sbml_model` i `cobrapy`. Gi en beskrivelse av innholdet (antall reaksjoner, metabolitter, gener osv.). Hvilke metabolske undersystemer er implementert i modellen?
7. **(ii)** Simuler den optimale vekstfenotypen under aerobe, minimale glukosebetingelser, ved å sette nedre grense for glukoseopptak (`EX_glc__D_e`) til en biologisk rimelig opptaksrate på −18.5 mmol gTV⁻¹t⁻¹ og oksygenopptaket `EX_o2_e` til −1000 mmol gTV⁻¹t⁻¹. Hva er den maksimale spesifikke vekstraten, og hva er opptaksfluksene for glukose, ammoniakk, oksygen og uorganisk fosfat i den optimale løsningen?
8. **(iii)** Hva er sekresjonsprofilen ved anaerob vekst på glukose? Sammenlign med aerob vekst på glukose (ii), og gi en biokjemisk forklaring på forskjellene.
9. **(iv)** Visualiser reaksjonsfluksene for både den aerobe og den anaerobe fluksfenotypen ved hjelp av *E. coli*-kjernemodellens stoffskiftekart i Escher (lag en ordbok over reaksjons-id-er og tilhørende fluks, og skriv denne til en json-fil). Importer dataene i Escher ved å klikke Data → Load reaction data, og velg json-filen. Beskriv og diskuter forskjellen i fluksfordelinger.
10. **(v)** Med maksimal substratopptaksfluks satt til 10 mmol gTV⁻¹t⁻¹, maksimer veksten ved bruk av hver av karbonkildene i Tabell 1 (acetat, acetaldehyd, 2-oksoglutarat, etanol, D-fruktose, fumarat, D-glukose, L-glutamin, L-glutamat, D-laktat, L-malat, pyruvat, succinat) enkeltvis, under både aerobe og anaerobe betingelser.

---

## Prosjekt 4 [bekreftet] — Fenotype-faseplan (PhPP) og genessensialitet

### 1.1 Fenotype-faseplananalyse

1. **(i)** Bruk `cobrapy`-funksjonen `production_envelope` til å beregne vekstraten som funksjon av glukoseopptaksfluks når oksygen er ubegrenset, for *E. coli*-kjernemodellen. Plott vekst mot glukoseopptaksfluks fra 0 til −25 mmol gTV⁻¹t⁻¹.
2. **(ii)** Som i (i), men begrens nå oksygenopptaksfluksen til −10 mmol gTV⁻¹t⁻¹. Sammenlign og forklar forskjellene fra resultatene i (i).
3. **(iii)** Som i (i) og (ii), men med succinat som eneste karbonkilde. Sammenlign og forklar forskjellene fra (i) og (ii). Bruk de beregnede vekstratene fra Tabell 1 i Prosjekt 3 til å argumentere for resultatene dine.
4. **(iv)** Plott en 2D-PhPP med tilhørende skyggepriser for glukose og oksygen ved hjelp av `PhPP`-funksjonen og tilhørende plottefunksjoner i `tbtFunctions`-modulen. Bruk et `flux_range` jevnt fordelt mellom 0 og −20 med 50 datapunkter.
5. **(v)** Hvor mange unike faser har denne PhPP-en? Klassifiser dem som: dobbel substratbegrensning (α < 0), ufruktbar («futile») fase (α > 0), enkel substratbegrensning (π_x = 0 eller π_y = 0), eller ugjennomførbar («infeasible») fase.
6. **(vi)** Gitt den rimelige antakelsen om vekstoptimalitet, hvor tror du *E. coli*-stammer vil befinne seg på denne PhPP-en in vivo?

### 1.2 Genutslettingsanalyse

7. **(i-a)** Gjennomfør en enkeltgen-utslettingsstudie for alle genene i *E. coli*-kjernemodellen, under standard næringsmiljø (aerob glukose). Ved å lage et spredningsdiagram av relative vekstrater (mutant vekst / villtype vekst) for alle genutslettinger, definer hva du anser som et essensielt gen.
8. **(i-b)** Identifiser navn og funksjon til alle de essensielle genene du fant. Det kan være nyttig å se hvilke reaksjoner disse genene er assosiert med i modellen, men også å sjekke biokjemiske databaser som [EcoCyc](https://ecocyc.org/).
9. **(i-c)** Gi plausible forklaringer på hvorfor de er essensielle.
10. **(ii)** Endre den enkle karbonkilden fra glukose til acetat og gjenta analysen i (a) (ikke nødvendig å gå i detalj på funksjonen til hvert gen, men kommenter den generelle trenden). Identifiser også de essensielle genene som er felles for begge næringsmiljøene, og de som er spesifikke for acetat. Forklar hvorfor det er slik.
11. **(iii-a)** Gjennomfør en komplett dobbeltgen-utslettingsstudie av modellen i det opprinnelige næringsmiljøet. Hva er andelen essensielle dobbeltgen-knockouter?
12. **(iii-b)** Hvilke gener er involvert i flest essensielle dobbelt-knockout-kombinasjoner? Noen anelse om hvorfor?
13. **(iv)** Samme analyse som i (iii), men denne gangen med acetat som eneste karbonkilde.
14. **(v)** Bruk resultatene fra (i) og (iii) til å identifisere kun de syntetisk letale genkombinasjonene. Hvor mange er det?
15. **(vi)** Velg et delvis essensielt gen fra (a) (dvs. et gen som, når det utslettes, reduserer modellens relative vekstrate, men ikke under den valgte essensialitetsterskelen). Visualiser dets optimale fluksfordeling i Escher og sammenlign med villtypens fluksfordeling. Diskuter og forklar de observerte forskjellene i fluksfenotyper.

---

## Prosjekt 5 [bekreftet] — OptKnock og metabolsk ingeniørkunst

1. **(i)** Forklar hva flux variability-analyse (FVA) er, og hvordan den brukes til å finne fluksområder for reaksjoner i constraint-baserte metabolske modeller.
2. **(ii)** Ved bruk av *E. coli*-kjernemodellen: hva er fluksvariabiliteten for acetat- og succinatutskillelse når modellen vokser optimalt? Hva med ved 50 % av den optimale vekstraten? Er utskillelsen av disse metabolittene koblet til vekst? Diskuter.
3. **(iii)** Gi med egne ord en beskrivelse av OptKnock. Hva brukes den til, og hva er de underliggende antakelsene i rammeverket?
4. **(iv)** Vi skal nå bruke OptKnock, funnet som funksjonen `phonyOptKnock` i `tbtFunctions.py` på Blackboard, til å identifisere reaksjoner hvis tilhørende gener kan slås ut for å øke acetatutskillelsen. Som navnet antyder, er ikke dette en ordentlig implementasjon av OptKnock-algoritmen (den som egentlig skulle vært kompatibel med `cobrapy` er buggy og ganske plagsom). Denne brute-force-implementasjonen tester i stedet alle individuelle knockout-kombinasjoner (etter noe reaksjonsfiltrering) og rangerer dem basert på resultatene. Siden vi jobber med den relativt lille *E. coli*-kjernemodellen, går simulering av enkelt- og dobbelt-knockout-kombinasjoner relativt raskt. Vær imidlertid oppmerksom på tidskompleksiteten dersom du vil teste trippel- og firedobbel-knockout-strategier...
   - **(a)** I resultat-dataframen som returneres av `phonyOptKnock`, hva tror du er mest nyttig for å predikere acetatutskillelse — `fva_min` eller `fva_max`?
   - **(b)** Gjennomfør en enkelt-knockout-utslettelse med OptKnock for acetatutskillelse. Hvor mange kandidatmutanter har tvungen acetatproduksjon ved optimal vekst? Hva er den/de best presterende mutanten(e)?
   - **(c)** Gjenta analysen i (b), men nå med dobbelt-knockouter.
   - **(d)** Plott produksjonskonvolutten («production envelope») for acetatutskillelse mot vekst for villtypemodellen og en av de best presterende mutantene i (b–c). Forklar med egne ord hva denne figuren viser.
5. **(v)** Gjenta (iv)(b–d), men nå med succinatutskillelse som målreaksjon.
6. **(vi)** Velg en av de best presterende dobbelt-knockout-mutantene i (iv) eller (v), og visualiser dens optimale fluksfordeling og sammenlign med villtypens. Gi en biokjemisk forklaring på hvorfor mutanten har høyere utskillelse av acetat/succinat.
7. **(vii)** Forklar med egne ord minimization of metabolic adjustment (MOMA) og dens underliggende antakelser. Ved bruk av din valgte mutant i (iv) eller (v) c), simuler MOMA-fluksfordelingen og diskuter den resulterende vekstraten og utskillelsesfluksen for målmetabolitten. Hvis produksjonen av målmetabolitten er lavere enn for FBA-løsningen, hva kunne du gjort eksperimentelt for å forbedre utskillelsesfluksen?
8. **(viii)** Thraustochytrider er heterotrofe mikroorganismer som under nitrogenmangel og vekststans begynner å syntetisere og akkumulere store mengder lipider som inneholder ω-3-fettsyrer. Gitt det du har lært om OptKnock, diskuter hvorvidt denne metoden kan være anvendbar for dette spesifikke problemet, for å identifisere potensielle knockout-mutanter med økt lipidproduktivitet.
