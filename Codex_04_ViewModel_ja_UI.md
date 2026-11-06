# Codex Developer Spec – 04 ViewModel ja UI

Core tuottaa merkityksen; UI-portti muotoilee merkkijonot ja pikselit. Formaatio voidaan toteuttaa ja testata yhteisessä UI-kirjastossa, kun se ei riipu näytöstä.

## DisplayModel

```text
screen: DRIVE | JAT_RESULT | EDIT_START_TIME | AT_OVERLAY |
        MENU | EDIT | FINISH_RESULT
textColor: WHITE | RED | GREEN
backlightPercent: 10 | 20 | ... | 100
labelsVisible: bool
menuFontSize: SMALL | MEDIUM | LARGE
tripDisplayMode: TRIP_1 | TRIP_2 | BOTH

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

trip2:
  distanceFixed: int64

segments:
  current: {startPoint, endPoint, type, value}
  next: optional<{startPoint, endPoint, type, value}>

labelsVisible: bool
prompt: optional<PromptModel>
banner: optional<BannerModel>
manualSubtractActive: bool
timeAdjustmentEditing: bool
editedTimeAdjustmentSeconds: int32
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

- Pisteindeksi 0 formatoidaan `L`:ksi ja `FINISH_M`-päätepiste `M`:ksi.
- Widgetin yläselite on `MAALI` päätepisteelle `FINISH_M`, `JAT` päätepisteelle `JAT` ja muussa tapauksessa `MITTIS`, jos pistevälin tyyppi on `MITTIS`.

### Trip

- Alle 10 km:n itseisarvoinen matka: aina kolme desimaalia. Nopeusperusteisessa 1 m -tilassa 2343 m näkyy `2.343`; 10 m -tilassa sekä 2343 m että 2349 m näkyvät `2.340`.
- Vähintään 10 km:n itseisarvoinen matka pakottaa nykyisen kahden desimaalin 10 m -muodon, esimerkiksi `12.34`, nopeudesta riippumatta.
- Nopeusperusteinen tila on yhteinen Trip 1:lle ja Trip 2:lle; matkaraja sovelletaan erikseen. Rajat ovat yli 31 / alle 29 km/h, yhtäjaksoinen viive 1500 ms; katso [ensisijainen määrittely](4_Naytto_kilpailutila#43-tripin-näyttötarkkuus).
- Näyttöarvo katkaistaan kohti nollaa. Sisäinen millimetrimatka ei muutu.
- `BOTH` jakaa trip-widgetin kahdelle saman kokoiselle arvolle.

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

`showWidgetLabels` ohjaa tunnisteiden piirtämistä muuttamatta arvojen bounding
boxia, tasausta tai fonttikokoa. Trip 1:n erillistä pientä `1`-tunnistetta ei
piirretä kummassakaan tilassa.

Sama asetus ohjaa alareunan kontekstiohjeita. Kun asetus on `true`, vasemman painikkeen ohje tasataan vasemmalle, ylös/alas-ohje keskelle ja oikean painikkeen ohje oikealle. Jokainen näkyvä ohje nimeää sekä painikkeen että toiminnon. Kun asetus on `false`, ohjealuetta ei piirretä ja näkymä invalidioidaan kokonaan vanhojen tekstien poistamiseksi.

## JAT_RESULT

- `clock.value = arrivalClockTime`
- `clock.frozen = true`
- `clock.emphasized = true`
- `timeDelta.valueSeconds = trunc(finalDeltaMs / 1000)`
- `timeDelta.frozen = true`
- erillistä ihanneaikaa ei muodosteta näyttöön.

## FINISH_RESULT

- `clock.value` on maalin vaihtopistepainalluksen kellonaika ja pysyy jäädytettynä.
- Näyttö sisältää otsikon `MAALI`, kellonajan `HH:MM:SS` ja saturoivan kokonaispistemäärän `YHTEENSÄ n`.
- Maalinäkymä ei näytä `ODOTA LÄHTÖÄ`- tai `ODOTA LÄHTÖAIKAA` -tekstiä.
- `LEFT PRESS` tai `RIGHT PRESS` kuittaa näkymän perusnäkymään muuttamatta tallennettuja `StageResult`- tai `EventRecord`-arvoja.

## RESULT_VIEW

- Jaksonäkymä saa `StageResult`-arvon ja kokonaispisteet valmiina corelta.
- Jakson rivi on `JAKSO n  p`; sanaa `DELTA` ei lisätä.
- Alempi rivi on `YHTEENSÄ p`, ja se käyttää samaa tekstikokoa jakson pistemäärän kanssa.
- Tapahtumanäkymä saa valitun `EventRecord`-arvon ja näyttää tapahtumatyypin, kellonajan, jakson, pistevälin sekä peruutusmerkinnän.

## Renderöinnin käytännöt

- Käytä tasalevyisiä numeroita tai merkkikohtaista sijoittelua.
- ILI9488-portti renderöi PSRAM-spriteen mutta siirtää vain muuttuneet rajatut alueet. Perusnäkymän kello, trip ja kilpailualue ovat erillisiä siirtoalueita; muuttumattoman valikon valinta siirtää vain vasemman korostuspalkin.
- Staattista näkymää ei renderöidä määräajoin. Koko sprite siirretään näkymän tai tekstivärin vaihtuessa.
- 480×320 ILI9488 -profiilin SPI-kello on 40 MHz.
- Täysi laskentatarkkuus säilyy corella; renderöinti ei saa muuttaa runtime-arvoa.
- `backlightPercent` ohjaa portin PWM-taustavaloa välillä 10–100 %.
- `textColor` määrää kaikki käyttöliittymätekstit ja korostukset yhtenäisesti.
- `menuFontSize` valitsee yhden kolmesta yhtenäisestä fonttikoosta kaikille
  valikkoriveille ja näkyville selitteille.
- ILI9488-portissa kello piirretään perusnäkymän oikeaan alakulmaan.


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

## Issue #7–#9: uudet näyttöarvot

`DisplayModel.displayOn` ohjaa taustavaloa. `tripTenMeterPrecision` on yhteinen
nopeushystereesin tila; molemmat tripit formatoidaan sen avulla myös BOTH-tilassa.
Tilan muutos invalidioi trip-alueen myös silloin, kun matka ei muutu.
Nykyinen nopeuslähde on SpeedCalculatorin hyväksyttyyn pulssiväliin perustuva
nopeus nollanopeusaikakatkaisuineen; uutta nopeussuodatinta ei lisätä.

`PulseDiagnostics`-sivu saa lukon alla kopioidun laskuri- ja aikaleimatilannekuvan.
GPIO ja laskettava reuna tulevat board-profiilista. Diagnostiikan päivitysväli
on 2000 ms; normaali ajonäytön päivitysväli säilyy.
