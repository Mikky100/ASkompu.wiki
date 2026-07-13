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
idealSegmentMs = segmentDistanceMm × 3600 / speedKmh
tIdealMs = idealBeforeSegmentMs + idealSegmentMs
deltaMs = tIdealMs − tRealMs
```

Jos matka tallennetaan muussa fixed-point-yksikössä, kaava sovitetaan yksikköön ja jaon katkaisusääntö testataan.

## WAIT_START

Hyväksytty `stageStartClockTime` määrittää toteutuneen ajan:

```text
tRealMs = nowClock − stageStartClockTime
```

Ennen lähtöä `tRealMs` saa olla negatiivinen, jolloin aikaero on positiivinen. Menneisyyteen hyväksytty aika tuottaa myöhästymisen välittömästi.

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
