# Samklang – kortspill

Et rolig samarbeidsspill der laget skal legge kortene 1–100 i stigende rekkefølge uten å snakke. Reglene står under fanen «Regler» i spillet.

## Spill

- **Mot datamaskinen:** 1 person og 1–3 datamotspillere. Virker uten nett etter første åpning.
- **Med andre:** hver spiller bruker sin egen telefon eller PC. Ingen innlogging trengs, bare nett.
  1. Verten velger «Med andre», skriver navnet sitt og trykker **Lag nytt bord**. Da får verten en kode på fire bokstaver og en lenke.
  2. De andre åpner lenken, eller åpner spillet og skriver inn koden, og trykker **Bli med**.
  3. Verten kan legge til datamotspillere til dere er fire, og trykker **Start spillet**.

Verten styrer bordet, så verten må holde spillet åpent. Mister en spiller forbindelsen, tar en datamotspiller over plassen.

## Teknisk

- `index.html`: hele spillet.
- `peerjs.min.js`: [PeerJS](https://peerjs.com) 1.5.4 (MIT-lisens, se `peerjs-LICENSE.txt`), lagt inn lokalt.
- Spillerne kobles direkte til verten med WebRTC. For å finne hverandre bruker de PeerJS sin gratis offentlige tjeneste (`0.peerjs.com`). Den ser bare tilfeldige ID-er, men selve spilldataene kan gå via en relétjener hvis nettet blokkerer direkte tilkobling.
- I sjeldne tilfeller, for eksempel på enkelte jobbnett eller mobilnett med streng brannmur, får ikke spillerne kontakt med hverandre. Da hjelper det ofte å bytte mellom wifi og mobildata.
- Kilde: artefakten «Samklang – kortspill» på claude.ai. Den versjonen bruker Claudes delte rom. Denne bruker PeerJS i stedet.
