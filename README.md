# Løft og løp

Et 12-ukers program for sterkere bein og setemuskler som tar hensyn til løpingen, med qi gong, pust og daglige rutiner for bekkenbunn, skulder og nakke. Appen har tidtaker, figurer som viser bevegelsene, forslag til vekt og en logg over det du har gjort.

Hele appen er én HTML-fil. Den kan installeres på telefonen og virker uten nett.

---

## Installer på telefonen

Appen må ligge på en nettadresse med https, for eksempel GitHub Pages. Se [Publisering](#publisering).

**iPhone (Safari):** åpne adressen, trykk Del-knappen og velg **Legg til på Hjem-skjerm**.

**Android (Chrome):** åpne adressen, trykk menyen ⋮ og velg **Installer app** eller **Legg til på startskjermen**.

Etter første åpning starter appen også uten nett. Fontene lagres første gang de lastes.

---

## Innhold

| Fane | Innhold |
|------|---------|
| **I dag** | Startsiden. Morgensjekk med energiscore og søvnpoengsum fra Samsung Health og egen følelse fra 1 til 10. Det laveste tallet gir dagen en farge, og appen foreslår trening, ambisjon, fokusblokker og kveldstider. Alt kan overstyres. Se [I dag](#i-dag). |
| **Økt** | Dagens økt etter ukeplanen, eller en annen du velger. Tidtaker, hvile, sett og reps, vekt med forslag, lyd og vibrasjon. Skjermen holdes våken under økta. Tale og toner leder deg, se [Lyd og tale](#lyd-og-tale). |
| **Uke** | 12-ukers plan i tre faser (Grunnlag, Tung, Hypertrofi) og en vanlig uke. |
| **Logg** | Nakke- og skulderminutter mot ukemålet, daglige rutiner, manuell registrering, siste økter, progresjon på hovedløftene og sikkerhetskopi. |
| **Grunnlag** | Hva programmet bygger på, med kilder. |
| **Innstillinger** (tannhjulet øverst) | Designsystem, lys eller mørk, alder og makspuls med pulssoner, lyd og vibrasjon. Innstillingene lagres sammen med loggen og blir med i sikkerhetskopien. |

Øktene er Styrke A, Styrke B, Kondisjon (rolig eller terskel), Qi gong (Baduanjin), Høst-qi gong, Vagus-pust, Skulder og nakke, Bekkenbunn, og Vagus-flyt.

**Vagus-flyt** (11 min) blander øvelser fra Skulder og nakke, qi gong og bekkenbunn i én pusterytme: inn 4 s, hold 3 s med svelg, ut 8 s med summing og knip. Knipet ligger på utpusten, fordi bekkenbunnen løftes sammen med mellomgulvet når du puster ut. Økta haker av Vagus-pust og Skulder og nakke i loggen og teller mot nakkeminuttene, men erstatter ikke bekkenbunnsrutinen.

Appen har to designsystemer. **Kraft** er standard: varm og lys palett, Atkinson Hyperlegible og større tekst. **Løft og løp** er mørk editorial med farge etter muskelgruppe. Begge finnes i lys og mørk variant.

Uke 1 startet mandag 19. oktober 2026. Startdatoen står i funksjonen `curWeek()` i `index.html`.

---

## I dag

Morgensjekken tar under et halvt minutt. Dagen får farge etter det laveste av de tre tallene:

| Farge | Når | Trening | Ambisjon | Fokusblokker |
|-------|-----|---------|----------|--------------|
| Grønn | Energi minst 70, søvn minst 60 og følelse minst 6 | Dagens planlagte økt | Full dag | 3 × 30 min |
| Gul | Alt mellom grønn og rød | Rolig økt, for eksempel qi gong i stedet for styrke | Halv dag | 2 × 25 min |
| Rød | Energi under 50, søvn under 40 eller følelse 3 eller lavere | Vagus-flyt | Bare ett anker | Ingen |

- **Overstyring:** alle forslag kan endres. Det du velger selv, merkes «Valgt selv», og appen viser hvor ofte du har overstyrt de siste fire ukene.
- **Morgenrutine:** medisin, opp kl. 08, ute i frisk luft og strekk. Medisinpunktet er markert til det er krysset av. Selve påminnelsen ligger som alarm på telefonen, fordi en nettapp ikke kan varsle sikkert når den er lukket.
- **Fokusblokker:** hver blokk starter med 2½ minutt vagus-oppvarming og viser bare én oppgave.
- **Kveld:** skjerm av kl. 23 og i seng kl. 00, med mulighet til å flytte en halvtime for én kveld.
- **Brainwave:** lenke til coachen når du står fast.

Grensene er et utgangspunkt, ikke medisinske råd. Planen er å bytte dem ut med din egen baseline når import fra Samsung Health er på plass.

## Egen økt

Under Økt → **Mine økter → Lag egen økt** setter du sammen din egen økt.

- **Velg øvelser** fra alle øktene, gruppert etter tema. De tas i den rekkefølgen du huker dem av. Hurtigvalg legger til hele grupper, for eksempel «Strikk rygg og nakke».
- **Sett og reps:** 1–5 sett per øvelse, alle sett av én øvelse før neste, med tempo, telling og hvile. Øvelser uten reps, som pust og qi gong, kjøres på tid.
- **Runder på tid:** 30, 45 eller 60 s per øvelse, med 15 s pause (20 s ved 60 s) og 1–4 runder.
- **Favoritter** lagres med eget navn under Mine økter og startes med ett trykk. Endrer du en favoritt, vises den som «(endret)» til du lagrer. Favorittene blir med i sikkerhetskopien.
- **I loggen** lagres økta med navn og øvelser og teller mot nakkeminuttene. En daglig rutine hakes av bare når hele rutinen er med, for eksempel alle fem øvelsene i Skulder og nakke.

## Lyd og tale

Appen bruker telefonens egen norske stemme og toner laget i nettleseren. Begge virker uten nett.

- **Rolige økter** (qi gong, Høst-qi gong, Skulder og nakke, Bekkenbunn, Vagus-pust og Vagus-flyt): stemmen forklarer øvelsen og leser pusten fra figuren. Ny øvelse markeres med en klangskål i stedet for pip.
- **Stemmen trapper ned:** første runde full veiledning, andre runde korte ord («Inn», «Hold», «Ut»), deretter bare en tone når pusten skifter. En lys tone betyr inn, en mørk betyr ut. Raske bevegelser får et klikk i takt de to første rundene.
- **Styrke:** innledning med sett, vekt og reps, så nedtelling 3–2–1. Hver rep har en stigende tone opp, et pip i pausen og en fallende tone ned. Stemmen teller reps, sier «to igjen» og «Bytt ben» på ett-bens øvelser. Knappen «Start tempo på nytt» starter nedtellingen igjen hvis du ikke var klar.
- **Hvile:** stemmen sier hvor lang hvilen er, og ved 30 sekunder igjen hva som kommer, med sett og vekt.

Alt kan skrus av hver for seg under Innstillinger → Lyd og vibrasjon, og «Lyd av» i økta skrur av alt.

## Data og sikkerhetskopi

Loggen lagres i nettleseren på enheten (`localStorage`, nøkkel `loft-og-lop`). Den trenger ingen konto, men følger ikke med til andre enheter.

- **Last ned logg** under Logg → Sikkerhetskopi lagrer alt som en JSON-fil.
- **Hent inn logg** slår en fil sammen med det som allerede ligger der. Ingenting blir overskrevet, og samme fil kan hentes inn flere ganger uten at økter dobles.
- Appen ber nettleseren om varig lagring, så loggen ikke ryddes bort når det blir lite plass.
- Sletter du nettstedsdata for adressen, forsvinner loggen. Ta en sikkerhetskopi først.

Åpnes appen som artifact på claude.ai, lagres loggen også i kontoen der. Den loggen flyttes ikke automatisk til en installert versjon.

---

## Tilgjengelighet (WCAG 2.2 AA)

Appen er testet med axe-core (regler for WCAG 2.0, 2.1 og 2.2, nivå A og AA) i alle faner, i Innstillinger og under en pågående økt, i begge designsystemer og i lys og mørk variant. Resultatet var ingen brudd. Verktøy finner ikke alt, så det viktigste er også sjekket for hånd:

| Krav | Slik er det løst |
|------|------------------|
| **1.1.1** Ikke-tekstlig innhold | Hver figur har en tekstbeskrivelse av bevegelsen. Ukegrafen og dagsprikkene har tekst for skjermleser. |
| **1.3.1** Informasjon og relasjoner | Overskrifter, lister, tabeller med `scope` og `caption`, og ekte `<label>` på alle felt. |
| **1.4.3** Kontrast for tekst | All tekst har minst 4.5:1 i begge tema, også tempo-teksten i figurene. |
| **1.4.10** Reflow | Ingen sidelengs scrolling ned til 320 px bredde. |
| **1.4.11** Kontrast for ikke-tekst | Kanten rundt skjemafelt, valgene i Innstillinger og tomme dagsprikker har minst 3:1 i begge designsystemer. |
| **2.1.1** Tastatur | Alt kan brukes med Tab, Enter og mellomrom. |
| **2.3.3** Animasjon | `prefers-reduced-motion` stopper figuranimasjonene og viser en stillestående versjon. |
| **2.4.1** Hopp over blokker | Lenken «Hopp til innhold» kommer først. |
| **2.4.3** Fokusrekkefølge | Fokus blir på samme knapp når visningen tegnes på nytt, og flyttes til hovedknappen ved nytt steg i økta. |
| **2.4.7 / 2.4.11** Synlig fokus | Tydelig fokusring på alt som kan fokuseres, også den skjulte filvelgeren. Fokus skjules ikke bak den faste knapperaden. |
| **2.5.8** Målstørrelse | Knapper og felt er minst 44–48 px høye. |
| **3.1.1** Språk | `<html lang="nb">`. |
| **3.2.5** Endring på forespørsel | Lenker som åpner ny fane sier fra om det til skjermleser. |
| **4.1.2** Navn, rolle, verdi | Valgknapper bruker `aria-pressed`, aktiv fane bruker `aria-current`, og pluss/minus sier hvilket felt de endrer («Vekt (kg) pluss 2,5»). |
| **4.1.3** Statusmeldinger | Nytt steg, pause, lagring og import leses opp via `aria-live`. |

Brukeren kan zoome fritt, fordi `maximum-scale` ikke er satt.

---

## Publisering

Appen trenger ikke noe byggesteg. Med **GitHub Pages**:

1. Gå til repoets **Settings → Pages**.
2. Velg **Deploy from a branch**, grenen `main` og mappen `/ (root)`.
3. Etter et par minutter ligger appen på `https://kjerstiaga.github.io/kari-trening/`.

Åpnes `index.html` rett fra disken (`file://`), virker appen, men den kan ikke installeres eller brukes uten nett.

**Ny versjon:** når `index.html` eller ikonene endres, øk `VERSION` i `sw.js`. Appen henter alltid nyeste versjon når den er på nett, og versjonsnummeret rydder bort gammelt lager.

---

## Filer

| Fil | Hva den er |
|-----|------------|
| `index.html` | Hele appen: HTML, CSS og JavaScript. |
| `manifest.webmanifest` | Navn, farger og ikoner for installasjon. |
| `sw.js` | Service worker som gjør at appen virker uten nett. |
| `icons/` | App-ikon som SVG og PNG (192, 512, maskerbar 512 og 180 for iPhone). |

## Teknisk

- Ren HTML, CSS og JavaScript, uten rammeverk eller byggesteg.
- Fonter fra Google Fonts: Bricolage Grotesque og Atkinson Hyperlegible (Kraft), Playfair Display, DM Sans og DM Mono (Løft og løp).
- Lys eller mørk velges i Innstillinger, eller følger telefonen.
