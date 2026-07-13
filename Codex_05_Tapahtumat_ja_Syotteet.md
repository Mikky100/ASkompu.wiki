# Codex Developer Spec – 05 Tapahtumat ja syötteet

## ButtonId

```text
UP | DOWN | LEFT | RIGHT | POINT | AT | TRIP_RESET | FOOT_RESET
```

Erillistä `TK`-painiketta ei ole.

## ButtonEvent

```text
buttonId: ButtonId
eventType: PRESS | RELEASE | LONG_START | LONG_REPEAT
clockTime: ClockTime
monotonicTime: MonotonicTime
```

Portti vastaa debouncesta ja painalluksen kestosta. Corelle toimitetaan semanttiset tapahtumat.

### Erityissäännöt

- `POINT RELEASE` ennen pitkän painalluksen rajaa: normaali vaihtopistetapahtuma.
- `POINT LONG_START`: avaa lisämääräys/TK-valinnan; seuraava release ei muodosta pistettä.
- `AT RELEASE`: AT-tapahtuma.
- `TRIP_RESET` ja `FOOT_RESET`: sama domain-toiminto; nollaus on voimassa painalluksen ajan ja kertymä alkaa vapautuksesta, jos portti toteuttaa painettuna pidettävän nollauksen.
- `UP/DOWN LONG_REPEAT`: yksi vakio toistonopeus.
- `LEFT LONG_START`: keskeytä nykyinen UI-toiminto sen vahvistussäännön mukaan.

## DistancePulseEvent

```text
pulseCount: uint32
reverseActive: bool
clockTime: ClockTime
monotonicTime: MonotonicTime
```

Portti MAY muuntaa pulssit fixed-point-matkaksi:

```text
DistanceIncrementEvent {
  distanceFixed: signed int64
  clockTime
  monotonicTime
}
```

Peruutus tuottaa negatiivisen lisäyksen.

## ReverseSignalEvent

Peruutussignaalin muutos tallennetaan erillisenä tapahtumana, jotta historia voidaan laskea uudelleen.

## TickEvent

Core saa monotonisen ja kellonajan jokaisessa stepissä. Tyhjä tick MAY ajaa tilakoneen aikarajat, lähtöhetken, painikepromptien vanhenemisen ja UI-ajastimet. Suositeltu step-taajuus on porttikohtaisesti 20–50 Hz.

## Tapahtumajärjestys

Saman stepin tapahtumat käsitellään `monotonicTime`-järjestyksessä. Jos aikaleimat ovat samat, portti säilyttää havaintojärjestyksen. JAT:n tuloaika tulee `POINT RELEASE` -tapahtumasta, ei sitä seuraavasta tickistä.
