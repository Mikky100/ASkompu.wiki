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

## WAIT_START

Hyväksytty `stageStartClockTime` määrittää toteutuneen ajan:

```text
tRealMs = nowClock − stageStartClockTime
```

Ennen lähtöä `tRealMs` saa olla negatiivinen, jolloin aikaero on positiivinen. Menneisyyteen hyväksytty aika tuottaa myöhästymisen välittömästi.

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

Tarkkuus on vain UI-tila:

```text
if distanceKm >= 10:
  effectiveMode = TEN_METER
else if configuredMode == AUTO:
  if filteredSpeedKmh > high for dwell: effectiveMode = TEN_METER
  if filteredSpeedKmh < low  for dwell: effectiveMode = METER
```

Välillä `low..high` tila säilyy. Sisäistä trip-matkaa ei katkaista.
