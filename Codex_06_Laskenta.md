# Codex Developer Spec – 06 Laskenta

## Yksiköt ja katkaisu

```text
deltaMs = tIdealMs − tRealMs
deltaSeconds = truncateTowardZero(deltaMs / 1000)
```

- Aika säilytetään vähintään millisekunteina.
- Matka säilytetään dokumentoidussa fixed-point-yksikössä.
- Näyttö- tai pisteytysarvoa ei pyöristetä.
- Plus tarkoittaa ennakkoa ja miinus myöhää.

## TIME

```text
idealAtSegmentEndMs = idealBeforeSegmentMs
                    + durationSeconds × 1000
deltaMs = idealAtSegmentEndMs − tRealMs
```

TIME-arvo validoidaan välille 1–3599 s.

## SPEED

Vältä liukulukukertymää. Yksi mahdollinen rationaalinen muoto:

```text
idealSegmentMs = segmentDistanceMm × 36 / (10 × speedKmh)
tIdealMs = idealBeforeSegmentMs + idealSegmentMs
deltaMs = tIdealMs − tRealMs
```

Lähtökaava on `segmentDistanceM × 3600 / speedKmh`. Kun matka tallennetaan millimetreinä ja tulos halutaan millisekunteina, sitä vastaa yllä oleva kokonaislukumuoto. Toteutuksen SHOULD jakaa ennen kertomista tai käyttää muuta ylivuodolta suojaavaa kokonaislukumenetelmää. Jos matka tallennetaan muussa fixed-point-yksikössä, kaava sovitetaan yksikköön ja jaon katkaisusääntö testataan.

Fyysisen pulssin lyhin hyväksytty väli johdetaan kalibroinnista:

```text
minimumPulseIntervalUs = mmPerPulse × 3600 / 200
```

missä 200 on hyväksytty enimmäisnopeus km/h. Raja lasketaan uudelleen
käynnistyksessä ja hyväksytyn kalibrointimuutoksen jälkeen. Maadoittavasta
GPIO40-tulosta lasketaan laskeva reuna, jotta RC-verkon hitaampi nouseva reuna
ei siirrä pulssin ajoitusta.

Manuaalinen miinustus käyttää samaa allekirjoitettua matkapolkua kuin
peruutussignaali: pulssi vähentää fyysistä, jakso-, pisteväli- ja molempia
tripmatkoja. Tila on sallittu vain käynnissä olevalla SPEED-välillä.

## WAIT_START

Hyväksytty `stageStartClockTime` määrittää toteutuneen ajan:

```text
tRealMs = nowClock − stageStartClockTime
```

Ennen lähtöä `tRealMs` saa olla negatiivinen, jolloin aikaero on positiivinen. Menneisyyteen hyväksytty aika tuottaa myöhästymisen välittömästi.

JAT:n valmistunut jakso ja sen kilpailukertymät nollataan ennen uuden
lähtöajan käyttöä, mutta `tRealMs` alkaa tämän jälkeen elää heti yllä olevan
kaavan mukaisesti; se ei odota lähtöhetkeä nollassa.

Hyväksytty `AIKA+-`-korjaus lisätään kumulatiiviseen `tIdealMs`-arvoon
10 sekunnin askelina. Muokkausta ei sovelleta ennen hyväksyntää, ja peruminen
säilyttää aiemman ihanneajan.

Pelkkä `HH:MM` ei yksilöi päivää. Kun ajomääräyksessä ei ole päivämäärää, käynnistys yhdistää lähtöajan nykyhetkeä lähimpään saman kellonajan esiintymään enintään 12 tuntia menneisyydessä tai tulevaisuudessa. Näin esimerkiksi kello 23:50 hyväksytty lähtö 00:05 tarkoittaa seuraavaa vuorokautta ja kello 00:10 hyväksytty lähtö 23:59 edellistä vuorokautta. Yli 12 tunnin päähän ajoitettava lähtö edellyttää myöhemmin päivämäärän tai erillisen vuorokausivalinnan.

## Takautuva uudelleenlaskenta

Lähtöajan tai aktiivisen pistevälialueen hyväksytty muutos:

1. valitsee muuttumattoman fyysisen nollapisteen
2. lukee tapahtuma- ja matkahistorian nollapisteestä nykyhetkeen
3. laskee `tRealMs`, `tIdealMs`, `segmentDistance` ja `deltaMs` uudelleen
4. ei muuta fyysistä matkaa tai tripin nollaushetkeä.

## EMIT-ULA/MLA

JAT:n ja fyysisen ULA/MLA-lähtöpisteen väliset pulssit kirjataan fyysiseen historiaan mutta eivät uuden jakson `stageDistance`- tai `segmentDistance`-arvoon. Nollapiste asetetaan ajan hyväksymispisteessä.

## Tripin automaattitarkkuus

Sisäisen näytön tarkkuus on vain UI-tila, yhteinen Trip 1:lle ja Trip 2:lle.
Lähtötila on `METER`. Tilaa päivitetään suodatetun nopeuden perusteella:

```text
if filteredSpeedKmh > 31 continuously for 1500 ms:
  speedMode = TEN_METER
if filteredSpeedKmh < 29 continuously for 1500 ms:
  speedMode = METER
```

Välillä 29–31 km/h (rajat mukaan lukien) tila säilyy. Ehdon keskeytyminen
nollaa kyseisen vaihdon viiveen. Nopeusperusteinen tila ei ole ulkoisen näytön asetus.

Kummankin tripin esitystapa ratkaistaan erikseen:

- `abs(distanceMm) < 10000000`: kolme desimaalia; `METER` katkaisee täysiin metreihin ja `TEN_METER` täysiin kymmenmetreihin kohti nollaa.
- `abs(distanceMm) >= 10000000`: nykyinen kahden desimaalin 10 m -muoto nopeustilasta riippumatta.

Esimerkiksi 2343 m ja 2349 m näkyvät `TEN_METER`-tilassa molemmat `2.340`.
Sisäistä trip-matkaa ei katkaista. Ensisijainen toiminnallinen määrittely on
[tripin näyttötarkkuus](4_Naytto_kilpailutila#43-tripin-näyttötarkkuus).

## JAT+ULA/MLA: viivästetty pistevälin osuus

Kun `stageIndex > 0`, JAT-tyyppi on `EMIT_ULA` tai `EMIT_MLA` ja tila on
`WAIT_START`, aktiivisen pistevälin osuus ei sisälly ihanneaikaan. Hyväksytty
lähtö määrää edelleen `tRealMs`-arvon. Lähtöhetkellä tilan vaihto `RUNNING`-tilaan
aktivoi normaalin laskennan. Matkan fyysinen nollapiste ei muutu.
Alkuperäinen kilpailun lähtö ja muut JAT-tyypit säilyvät ennallaan.
