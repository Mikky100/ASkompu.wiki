# Codex Developer Spec – 04 ViewModel ja UI

Core tuottaa merkityksen; UI-portti muotoilee merkkijonot ja pikselit. Formaatio voidaan toteuttaa ja testata yhteisessä UI-kirjastossa, kun se ei riipu näytöstä.

## DisplayModel

```text
screen: DRIVE | JAT_RESULT | EDIT_START_TIME | AT_OVERLAY |
        MENU | EDIT | FINISH_RESULT

clock:
  value: ClockTime
  frozen: bool
  emphasized: bool

timeDelta:
  valueSeconds: int64
  format: TimeDeltaFormat
  frozen: bool
  align: RIGHT

trip1:
  distanceFixed: int64
  effectiveMode: METER | TEN_METER

trip2:
  distanceFixed: int64
  effectiveMode: METER | TEN_METER
  visible: bool

segments:
  current: {startPoint, endPoint, type, value}
  next: optional<{startPoint, endPoint, type, value}>

labelsVisible: bool
prompt: optional<PromptModel>
banner: optional<BannerModel>
```

`DisplayModel` ei sisällä pikselikoordinaatteja eikä valmiita yksikkötekstejä.

## Formatointisopimukset

### Aikaero

```text
formatDeltaSeconds(0)     -> "0"
formatDeltaSeconds(7)     -> "+7"
formatDeltaSeconds(-42)   -> "−42"
formatDeltaSeconds(-1234) -> "−1234"
```

- Ei etunollia.
- Oikealle tasattu laatikko mitoitetaan vähintään arvolle `−1234`.
- Minuutti–sekuntimuoto ei lisää minuutin etunollaa.

### Pisteväli

```text
TIME(220 s), points 6..7 -> "6-7 3:40"
SPEED(42), points 5..6   -> "5-6 42"
```

Yksikköä tai tyyppitekstiä ei lisätä. Nykyinen ja seuraava ovat sama widget; nykyinen piirretään suurempana.

### Trip

- `METER`: neljä numeroa, esimerkiksi `1.234`.
- `TEN_METER`: arvo katkaistaan 10 metriin ja viimeinen numero piirretään nollana, esimerkiksi `1.230`.
- Vähintään 10 km matka pakottaa nelinumeroisen 10 m -muodon, esimerkiksi `12.34`.
- `AUTO`: hystereesi 29/31 km/h ja oletusviive 1500 ms.

## LayoutProfile

```text
profileId: DisplayProfileId
widgets:
  widgetId: TRIP | TIME_DELTA | CLOCK | SEGMENTS
  xPct, yPct, wPct, hPct
  fontScale
  styleId
```

Validointi estää pakollisten widgetien haitallisen päällekkäisyyden ja arvon leikkautumisen. 480×272 ja 480×320 -portit voivat käyttää eri pikselitoteutusta samalle profiilitunnisteelle.

## Selitetila

`showWidgetLabels=true` lisää himmeät `TRIP`, `AIKAERO`, `KELLO/TULOAIKA` ja `PISTEVÄLIT`-otsikot. Se ei saa muuttaa arvon bounding boxia, tasausta tai fonttikokoa.

## JAT_RESULT

- `clock.value = arrivalClockTime`
- `clock.frozen = true`
- `clock.emphasized = true`
- `timeDelta.valueSeconds = trunc(finalDeltaMs / 1000)`
- `timeDelta.frozen = true`
- erillistä ihanneaikaa ei muodosteta näyttöön.

## Renderöinnin käytännöt

- Käytä tasalevyisiä numeroita tai merkkikohtaista sijoittelua.
- Päivitä vain muuttuneet glyphit/alueet, jos portti hyötyy siitä.
- Täysi laskentatarkkuus säilyy corella; renderöinti ei saa muuttaa runtime-arvoa.
- Kirkkaus- ja päivä/yöasetukset ovat porttikohtaisia, kunnes ne lisätään toiminnalliseen määrittelyyn.


## ExternalTripDisplayModel

```text
source: TRIP_1 | TRIP_2
distanceFixed: int64
stateSequence: uint64
acknowledgedCommandId: optional<uint64>
linkHealthy: bool
stale: bool
```

- Pääkompu tuottaa ulkoiselle näytölle täyden tarkkuuden matka-arvon.
- Ulkoinen portti soveltaa paikallista `ONE_METER`- tai `TEN_METERS`-esitystarkkuutta.
- Ulkoisen näytön tarkkuus ei saa muuttaa pääkompun `DisplayModel`-arvoja.
- Ulkoinen näyttö ilmaisee lähteen, paikallisen tarkkuuden ja vanhentuneen yhteyden.
- Nollaus näkyy vasta pääkompun vahvistamassa tilapäivityksessä.

## Tekstivärin tarkennus 2026-07-16

`DisplayModel` sisältää semanttisen `textColor: WHITE | RED | GREEN` -arvon.
Renderöinti käyttää sitä kaikissa kohdissa, jotka oletusprofiili piirtää
valkoisina. Arvo ei muuta korostus-, virhe-, otsikko- tai disabled-värien
semanttista merkitystä. Oletus on `WHITE`.
