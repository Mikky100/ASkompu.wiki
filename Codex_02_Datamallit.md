# Codex Developer Spec – 02 Datamallit (suositus)

## Enumeroinnit

- `SegmentType`: TIME, SPEED, MITTIS
- `PointType`: NORMAL, JAT, FINISH_M
- `CompetitionType`: EMIT, NON_EMIT
- `PostJATStartType`: ULA, ULA_PLUS_2, AUTO_PLUS_2

## SegmentDefinition (ajomääräysdata)

- `segmentIndex` (1..N)
- `segmentType` (TIME/SPEED/MITTIS)
- `value`:
  - TIME: sekuntia
  - SPEED: km/h (int)
  - MITTIS: metrejä (int)
- `pointTypeAtEnd`: NORMAL / JAT / FINISH_M
- `postJATStartType` (vain jos pointTypeAtEnd == JAT)

## RuntimeState (ajon aikainen tila)

- `competitionType`
- `currentSegmentIndex`
- `stageIndex` (jakso nro)
- `stageActive` (bool)
- `stageStartClockTime` (timestamp, myös jos mennyt ohi)
- `delta_ms` (ihanne - toteutunut)
- `t_real_ms` (jakson toteutunut)
- `t_ideal_ms` (jakson ihanne)
- `segmentDistance_m` (sisäinen matka edellisestä vaihtopisteestä)
- `calibrationK` (float/double tai fixed-point)
- `tkActive` (bool)
- `tkTargetSeconds` (660/1260/1860)
- `tkStartTimestamp`
- `freezeUntilTimestamp` (jos freeze on päällä)

## PersistentSettings

- pisteytyskertoimet: `lateFactor`, `earlyFactor`
- UI: `freezeSeconds`, `longPressDelayMs`, `repeatRateHz`
- layout-profiili valinta (valinnainen)
- `calibrationK`
