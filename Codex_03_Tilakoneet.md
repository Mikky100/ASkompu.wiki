# Codex Developer Spec – 03 Tilakoneet

## Kilpailun päätilakone

```text
IDLE
  └─ start time accepted ─> WAIT_START

WAIT_START
  ├─ now reaches start ───> RUNNING
  └─ start time edited ───> WAIT_START (recalculate)

RUNNING
  ├─ NORMAL point ────────> RUNNING (next segment)
  ├─ JAT point ───────────> JAT_RESULT
  └─ FINISH_M point ──────> FINISHED

JAT_RESULT
  ├─ timeout/right ───────> EDIT_START_TIME
  └─ resultSeconds == 0 ──> EDIT_START_TIME

EDIT_START_TIME
  ├─ accepted future time -> WAIT_START
  ├─ accepted past time ──> RUNNING (recalculate)
  └─ rejected ────────────> previous accepted state
```

## JAT-siirtymä

JAT-tapahtuma on jakamaton domain-operaatio:

1. päätä pisteväli ja jakso
2. ota `arrivalClockTime` painalluksen tapahtuma-ajasta
3. kopioi `deltaMs` kenttään `finalDeltaMs`
4. luo `StageResult` ja JAT-`EventRecord`
5. aseta `competitionState = JAT_RESULT`
6. aseta tulosvaiheen monotoninen päättymisaika.

UI jäädyttää tuloajan ja aikaeron `JAT_RESULT`-tilan ajaksi. Ihanneaika ei ole erillinen näyttöarvo.

## UI-tilat

Päätilan päällä MAY olla yksi UI-tila:

```text
DRIVE_VIEW | MAIN_MENU | ORDER_ACCESS_PROMPT | EDIT_ORDER | EDIT_START_TIME |
AT_OVERLAY | POINT_UNDO_PROMPT | ADDITIONAL_ORDER_MENU |
ROAD_BREAK_MENU | RESULT_VIEW
```

AT_OVERLAY ei muuta `CompetitionState`-arvoa. Trip reset käsitellään kaikissa UI-tiloissa.

## Olemassa olevan ajomääräyksen avaaminen

Kun `AJOMÄÄRÄYS` valitaan päävalikosta ja ajomääräys on olemassa, UI siirtyy aina tilaan `ORDER_ACCESS_PROMPT`, myös kun `CompetitionState` on `IDLE`:

```text
MAIN_MENU
  └─ AJOMÄÄRÄYS ───────────────> ORDER_ACCESS_PROMPT

ORDER_ACCESS_PROMPT
  ├─ ylös/alas ────────────────> MUOKKAA ↔ KORVAA
  ├─ oikea + MUOKKAA ──────────> EDIT_ORDER (nykyinen ajomääräys)
  ├─ oikea + KORVAA ───────────> EDIT_ORDER (uusi ajomääräys)
  └─ vasen ────────────────────> MAIN_MENU
```

Oletusvalinta on `MUOKKAA AJOMÄÄRÄYS`. `KORVAA AJOMÄÄRÄYS` aloittaa uuden ajomääräyksen kilpailutyypin valinnasta. `ORDER_ACCESS_PROMPT` ei muuta `CompetitionState`-arvoa eikä aktiivista ajomääräystä.

## Normaali vaihtopiste ja undo

NORMAL-piste luo `PointUndoSnapshot`-arvon ja kolmen sekunnin määräajan. Vasen määräajan sisällä palauttaa snapshotin ja merkitsee tapahtuman perutuksi. JAT- ja maalisnapshotia ei voi perua.

## AT

AT luo tapahtuman ja overlayn. Toinen AT kolmen sekunnin sisällä peruu edellisen. Overlay poistuu matkaehdon täyttyessä, mutta laskenta jatkuu koko ajan.

## Lisämääräys/TK

Pitkä vaihtopistepainallus avaa UI-valinnan eikä muodosta domainin vaihtopistettä. Hyväksytty `SegmentOverride` lasketaan aktiiviselle tai tulevalle alueelle. Erillistä `TK_ON`-kilpailutilaa tai automaattista eskalointia ei käytetä.

## Näytön virta

`displayOn` välitetään coresta näyttöportille, eikä se ole kilpailun päätila.
`displayOn=false` sammuttaa taustavalon mutta ei tick-, pulssi- tai painiketapahtumien käsittelyä.

## Issue #6 ja #7

ULA/MLA:n uuden jakson `WAIT_START` käyttää nollaa aktiivisen pistevälin
osuutena. `RUNNING` laskee osuuden normaalista määritelmästä; lisäystä ei tehdä
kertymää kasvattavana tick-operaationa. Näin viive, takautuva hyväksyntä ja
lähtöajan korjaus eivät monista lisäystä.

Core omistaa `displayOn`- ja käyttökertakohtaisen `powerButtonEnabled`-tilan.
Oletukset ovat true ja false. Portti välittää GPIO8:n vakaat muutokset ja
herättää näytön vakaasta painalluksesta myös silloin, kun normaali toiminto
toimitetaan vasta vapautuksessa. Normaali painiketoiminto säilyy.
Asetuksella ei ole NVS-avainta.
