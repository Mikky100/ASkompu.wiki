# Codex Developer Spec – 05 Tapahtumat ja syötteet

## ButtonId

```text
UP | DOWN | LEFT | RIGHT | POINT | AT | TRIP1_RESET | TRIP2_RESET | FOOT_RESET
```

Erillistä `TK`-painiketta ei ole.

## ButtonEvent

```text
buttonId: ButtonId
eventType: PRESS | RELEASE | LONG_START | LONG_REPEAT
clockTime: ClockTime
monotonicTime: MonotonicTime
```

Portti vastaa debouncesta ja painalluksen kestosta. Corelle toimitetaan semanttiset tapahtumat. ESP32-portissa jokaisen aktiivisen LOW-painikkeen `CHANGE`-keskeytys tallentaa fyysisen reunan ja monotonisen aikaleiman painikekohtaiseen rengaspuskuriin. `12 ms` debounce ja semanttinen tulkinta suoritetaan keskeytyksen ulkopuolella. Näin näyttösiirron aikana kokonaan tapahtunut lyhyt painallus ei katoa.

### Erityissäännöt

- `POINT RELEASE` ennen pitkän painalluksen rajaa: normaali vaihtopistetapahtuma.
- `POINT LONG_START`: avaa lisämääräys/TK-valinnan; seuraava release ei muodosta pistettä.
- `AT RELEASE`: AT-tapahtuma.
- Jos AT-overlay on jo näkyvissä, `AT RELEASE` vain piilottaa overlayn eikä luo
  tai peru tapahtumaa. Muulloin se luo uuden AT-tapahtuman.
- `TRIP1_RESET`: nollaa `internalResetTarget`-asetuksen mukaisen tripin.
- `TRIP2_RESET` ja `FOOT_RESET`: ovat kaksi ulkoista tuloa ja nollaavat saman
  `externalResetTarget`-asetuksen mukaisen tripin.
- Nollaus on voimassa painalluksen ajan ja kertymä alkaa vapautuksesta.
- JAT-tapahtumat MUST NOT muodostaa Trip 2 -nollausta, jäädytystä tai muuta Trip 2 -muutosta.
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

ESP32-S3 + ILI9488 -portissa nopeus on aktiivinen LOW GPIO40-tulo ja keskeytys
lasketaan laskevasta reunasta. Hyväksyttyjen reunojen minimiväli johdetaan
aktiivisesta millimetriä/pulssi-kertoimesta ja 200 km/h enimmäisnopeudesta.
Tätä nopeammat reunat hylätään ennen pulssimäärän kasvattamista. GPIO41 on
aktiivinen LOW peruutustulo, GPIO42/GPIO39 ulkoiset nollaukset ja GPIO8
valo-/virtakytkin. GPIO19/20 varataan natiivi-USB:lle.

Pulssiportti ylläpitää keskeytysturvallisesti havaittujen, hyväksyttyjen,
hylättyjen ja corelle välitettyjen pulssien laskureita sekä kiinteän 32 näytteen
historiapuskurin. Epäilyttävä pitkä hyväksytty väli jäädyttää historian.
Diagnostiikan nollaus ei nollaa tripejä, kalibrointia tai kilpailutilaa.
USB-sarjaportin `p` tuottaa ei-estävän diagnostiikkaraportin ja `r` nollaa vain
diagnostiikkalaskurit.

## ReverseSignalEvent

Peruutussignaalin muutos tallennetaan erillisenä tapahtumana, jotta historia voidaan laskea uudelleen.

## TickEvent

Core saa monotonisen ja kellonajan jokaisessa stepissä. Tyhjä tick MAY ajaa tilakoneen aikarajat, lähtöhetken, painikepromptien vanhenemisen ja UI-ajastimet. Suositeltu step-taajuus on porttikohtaisesti 20–50 Hz.

## Tapahtumajärjestys

Saman stepin tapahtumat käsitellään `monotonicTime`-järjestyksessä. Jos aikaleimat ovat samat, portti säilyttää havaintojärjestyksen. JAT:n tuloaika tulee `POINT RELEASE` -tapahtumasta, ei sitä seuraavasta tickistä.


## Ulkoisen tripnäytön tapahtumat

```text
ExternalTripResetRequest {
  channel: TRIP_1 | TRIP_2
  commandId: uint64
  clockTime
  monotonicTime
}
```

- Portti validoi kehyksen ja tarkistussumman ennen tapahtuman muodostamista.
- Sama `commandId` käsitellään enintään kerran.
- Automaattista uudelleenlähetystä ei tehdä yhteyden palauduttua.
- Hyväksytty komento kuitataan seuraavassa ulkoisen näytön tilapäivityksessä.
- LilyGOn piirilevypainikkeet saavat muodostaa kilpailutapahtumia vain testiympäristössä; autotestissä syöte tulee erillisestä kotelopainikkeesta.
