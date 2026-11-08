# Codex Developer Spec – 03 Tilakoneet

## Kilpailun päätilakone

```text
IDLE
  └─ start time accepted ─> WAIT_START

WAIT_START
  ├─ now reaches start ───> RUNNING (first segment may remain pending)
  ├─ point or movement ───> first segment armed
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
  ├─ ylös/alas ────────────────> UUSI ↔ MUOKKAA
  ├─ oikea + UUSI ─────────────> EDIT_ORDER (uusi ajomääräys)
  ├─ oikea + MUOKKAA ──────────> EDIT_ORDER (nykyinen ajomääräys)
  └─ vasen ────────────────────> MAIN_MENU
```

`EMIT_JAT_OFFSET` ohittaa käyttäjän `EDIT_START_TIME`-hyväksynnän:
`finishJat()` laskee tarkan tuloajan + lisäminuutit, hyväksyy sen samalla
tapahtumalla ja siirtyy suoraan `WAIT_START`- tai `RUNNING`-tilaan.
`JAT_RESULT` voi silti näkyä UI:n ajastettuna overlayna.

Aktivoimattoman ensimmäisen pistevälin aikana `deltaMs` sisältää vain eron
jakson lähtöaikaan. Pistevälin ihanneaika lisätään täsmälleen kerran ensimmäisen
vaihtopistepainalluksen tai liikkeen yhteydessä. DisplayModel näyttää välin
tällöin `next`-kentässä myös lähtöajan jo täytyttyä.

Oletusvalinta on `UUSI AJOMÄÄRÄYS`. Se aloittaa nykyisen ajomääräyksen
korvaavan uuden ajomääräyksen kilpailutyypin valinnasta. `MUOKKAA AJOMÄÄRÄYS`
avaa nykyisen ajomääräyksen. `ORDER_ACCESS_PROMPT` ei muuta
`CompetitionState`-arvoa eikä aktiivista ajomääräystä.

Muokkauseditorin hierarkia on `STAGE_SELECT -> BROWSE -> SEGMENT_TYPE/VALUE`.
`STAGE_SELECT` sisältää kilpailutasoisen lähtöajan sekä pistevälien JAT-rajoista
johdetut jaksot. `BROWSE` rajaa ylös/alas-liikkeen valitun jakson segmentteihin;
alas viimeisestä ja vasen palaavat kumpikin `STAGE_SELECT`-tilaan.

## Normaali vaihtopiste ja undo

NORMAL-piste luo `PointUndoSnapshot`-arvon ja kolmen sekunnin määräajan. Vasen määräajan sisällä palauttaa snapshotin ja merkitsee tapahtuman perutuksi. JAT- ja maalisnapshotia ei voi perua.

## AT

AT luo tapahtuman ja overlayn. Toinen AT overlayn ollessa näkyvissä piilottaa
sen muuttamatta tapahtumalokia. Seuraava AT luo uuden tapahtuman ja näyttää
uuden ajan. Overlay poistuu myös matkaehdon täyttyessä, mutta laskenta jatkuu
koko ajan.

## Lisämääräys/TK

Pitkä vaihtopistepainallus avaa UI-valinnan eikä muodosta domainin vaihtopistettä. Hyväksytty `SegmentOverride` lasketaan aktiiviselle tai tulevalle alueelle. Erillistä `TK_ON`-kilpailutilaa tai automaattista eskalointia ei käytetä.

## Näytön virta

`displayOn` on portin tila, ei kilpailun päätila. `displayOn=false` estää piirtämisen mutta ei tick-, pulssi- tai painiketapahtumien käsittelyä.
