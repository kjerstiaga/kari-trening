# GTD – Få ting gjort

En enkel app for Getting Things Done: fang alt i innboksen, avklar hva hver ting er, organiser i lister og gjør en ukentlig gjennomgang. Én HTML-fil, uten rammeverk eller byggesteg.

På GitHub Pages ligger den på `https://kjerstiaga.github.io/kari-trening/gtd/`.

## Lister

| Liste | Innhold |
|-------|---------|
| **Innboks** | Alt du fanger. Trykk **Avklar** for å bestemme hva det er: gjør det nå (under 2 min), neste handling med kontekst, venter på, kanskje senere eller slett. |
| **Neste handlinger** | Gruppert etter kontekst (@Hjemme, @Jobb, @Telefon …). Huk av når noe er gjort. |
| **Prosjekter** | Resultater som krever mer enn ett steg. Prosjekter uten neste handling blir markert. |
| **Venter på** og **Kanskje senere** | Kan gjøres aktive, fullføres eller slettes. |
| **Gjennomgang** | Sjekkliste for ukentlig gjennomgang, oversikt, fullførte og sikkerhetskopi. |

## Data

Alt lagres i nettleseren (`localStorage`, nøkkel `gtd-app-v1`). Data fra artifact-versjonen på claude.ai følger ikke med, fordi den ligger på en annen adresse. Under **Gjennomgang → Sikkerhetskopi** kan du laste ned alt som en fil og hente den inn igjen, for eksempel på en annen enhet. Innhenting legger bare til det som mangler.

## Design

Appen bruker **Kraft**-designsystemet fra Løft og løp: varm, lys palett, Atkinson Hyperlegible Next til tekst, Bricolage Grotesque til overskrifter, større tekst, runde kort og pilleformede hovedknapper. Mørk variant følger telefonens innstilling.

## Tilgjengelighet (WCAG 2.2 AA)

Testet med axe-core (WCAG 2.0, 2.1 og 2.2, A og AA, pluss beste praksis) i alle lister, i lys og mørk variant og i 320, 390 og 1024 px bredde. Resultatet var ingen brudd. I tillegg:

| Krav | Slik er det løst |
|------|------------------|
| **1.3.1** Informasjon og relasjoner | Overskrifter, lister, `fieldset`/`legend` og ekte `<label>`. Hjelpetekst er koblet med `aria-describedby`. |
| **1.4.3 / 1.4.11** Kontrast | Tekst minst 4.5:1, kanter på felt og knapper minst 3:1, i begge varianter. |
| **1.4.10** Reflow | Menyen brytes på flere linjer, lange oppgaver brytes. Ingen sidelengs scrolling ned til 320 px. |
| **2.2.1** Tidsbegrensning | Angre-linjen forsvinner ikke av seg selv. |
| **2.4.2** Sidetittel | Tittelen viser hvilken liste du er i. |
| **2.4.3** Fokusrekkefølge | Etter sletting, fullføring eller avklaring havner fokus på neste punkt i listen, ikke øverst på siden. **Avbryt** sender fokus tilbake til **Avklar**-knappen. |
| **2.4.7 / 2.4.11** Synlig fokus | Tykk fokusring med luft rundt. Ingen faste elementer som dekker fokus. |
| **2.5.3** Navn i etikett | Skjermleser-navn starter med den synlige teksten, for eksempel «Slett: Kjøp melk». |
| **2.5.8** Målstørrelse | Alle knapper og felt er minst 44 px. |
| **3.1.1** Språk | `<html lang="nb">`. |
| **3.2.2** Ved input | Å huke av en neste handling flytter ikke fokus og fjerner ikke punktet. Det blir stående gjennomstreket til du bytter liste, så du kan angre ved å fjerne haken. |
| **3.3.1 / 3.3.3** Feil | Tomt felt gir en feilmelding med forslag, koblet til feltet med `aria-invalid` og `aria-describedby`. |
| **3.3.4** Unngå feil | Sletting, tømming og nullstilling kan angres. |
| **4.1.3** Statusmeldinger | Alt som skjer leses opp via `aria-live`. |

Escape lukker avklar-skjemaet. `forced-colors` (Windows høy kontrast) og `prefers-reduced-motion` støttes.
