# Codex Developer Spec – 07 Pisteytys

Pisteytys ajetaan JAT- ja maalioperaation sisällä pysäytetystä `finalDeltaMs`-arvosta.

```text
finalDeltaSeconds = truncateTowardZero(finalDeltaMs / 1000)
lateSeconds  = max(0, −finalDeltaSeconds)
earlySeconds = max(0,  finalDeltaSeconds)
points = lateSeconds × lateFactor + earlySeconds × earlyFactor
```

Oletukset:

```text
lateFactor = 1
earlyFactor = 3
```

Tulos:

```text
StageResult {
  stageIndex
  endPointType
  endClockTime
  finalDeltaSeconds
  lateSeconds
  earlySeconds
  points
}
```

```text
totalPoints = sum(stageResults.points)
```

AT ei nykyisessä määrittelyssä muodosta `StageResult`-arvoa. Kertoimien muuttaminen ei muuta jo tallennettuja jakson pisteitä automaattisesti; mahdollinen uudelleenpisteytys on erillinen tuleva toiminto.

## Testit

Vähimmäistapaukset:

- `deltaMs = 0`
- positiivinen ja negatiivinen alle sekunnin arvo
- tarkka ±1 s
- katkaisu kohti nollaa, esimerkiksi ±1999 ms
- suuret nelinumeroiset sekuntiarvot
- kokonaispisteiden summa useasta jaksosta.
