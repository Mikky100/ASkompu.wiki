# Codex Developer Spec – 02 Datamallit

Kenttien nimet ovat suositeltuja vakaita tunnisteita. Toteutus voi käyttää eri ohjelmointikielen syntaksia, mutta merkitys ja yksiköt pitää säilyttää.

## Enumeroinnit

```text
SegmentType       = TIME | SPEED | MITTIS
PointType         = NORMAL | JAT | FINISH_M
CompetitionType   = EMIT | NON_EMIT
JatType           = MANNED_JAT | EMIT_JAT_OFFSET | EMIT_MLA | EMIT_ULA
CompetitionState  = IDLE | WAIT_START | RUNNING | JAT_RESULT |
                    EDIT_START_TIME | FINISHED
TripChannel       = TRIP_1 | TRIP_2
TripDisplayMode   = TRIP_1 | TRIP_2 | BOTH
TripResetTarget   = TRIP_1 | TRIP_2
MenuFontSize      = SMALL | MEDIUM | LARGE
ExternalTripPrecision = ONE_METER | TEN_METERS
TimeDeltaFormat   = SECONDS | MINUTES_SECONDS
DisplayProfileId  = INTERNAL_TRIP | EXTERNAL_TRIP | TIME_DELTA_FOCUS
TextColor         = WHITE | RED | GREEN
```

## RouteOrder

```text
schemaVersion: uint16
competitionType: CompetitionType
startHour: uint8                         # 0..23
startMinute: uint8                       # 0..59
segments: SegmentDefinition[]
```

- `competitionType` valitaan arvoksi `EMIT` tai `NON_EMIT` ennen ensimmäisen pistevälin syöttöä.
- Kenttä on ajomääräyksen sisällä muuttumaton. Kilpailutyypin vaihtaminen luo uuden ajomääräysluonnoksen alusta.
- `JatType` säilyttää enumeraatiossa määritetyn nykyisen merkityksensä: `MANNED_JAT`, `EMIT_JAT_OFFSET`, `EMIT_MLA` tai `EMIT_ULA`.

## SegmentDefinition

```text
segmentIndex: uint16
startPointIndex: uint16
endPointIndex: uint16
segmentType: SegmentType
value:
  TIME   -> durationSeconds: uint16       # 1..3599
  SPEED  -> speedKmh: uint16              # 1..99
  MITTIS -> referenceDistanceM: uint32    # 1000..9999
            mittisDurationSeconds: uint16 # 1..3599, saman pistevälin ajoaika
pointTypeAtEnd: PointType
jatType: optional<JatType>
jatOffsetMinutes: optional<int16>
```

MITTIS on yksi pisteväli. `referenceDistanceM` ja `mittisDurationSeconds`
kuuluvat samaan `SegmentDefinition`-arvoon; MITTIS ei muodosta erillistä
seuraavaa TIME-segmenttiä.

## RuntimeState

```text
competitionState: CompetitionState
competitionType: CompetitionType
currentSegmentIndex: uint16
stageIndex: uint16

stageStartClockTime: optional<ClockTime>
tRealMs: int64
tIdealMs: int64
deltaMs: int64

physicalDistanceFixed: int64
stageDistanceFixed: int64
segmentDistanceFixed: int64
trip1DistanceFixed: int64
trip2DistanceFixed: int64
speedFilteredKmhFixed: int32
reverseActive: bool
manualSubtractActive: bool
timeAdjustmentSeconds: int32

arrivalClockTime: optional<ClockTime>
finalDeltaMs: optional<int64>
jatResultUntilMono: optional<MonotonicTime>
proposedStartClockTime: optional<ClockTime>
acceptedStartClockTime: optional<ClockTime>

pendingPointUndo: optional<PointUndoSnapshot>
activeOverride: optional<SegmentOverride>
```

Matka-arvot käyttävät yhtä dokumentoitua fixed-point-yksikköä, esimerkiksi sadasosamillimetriä.

## PersistentSettings

```text
schemaVersion: uint16
mmPerPulseFixed: int64
lateFactor: uint16
earlyFactor: uint16

debounceMs: uint16                 # default 12
pointLongPressMs: uint16           # default 1200
longPressDelayMs: uint16
repeatRateHz: uint16

displayProfile: DisplayProfileId
textColor: TextColor                 # default WHITE
backlightPercent: uint8            # 10..100, default 60
showWidgetLabels: bool             # default true
menuFontSize: MenuFontSize         # default MEDIUM
timeDeltaFormat: TimeDeltaFormat   # default SECONDS
jatResultSeconds: uint8            # 0..20, default 5
atDisplayDistanceM: uint8          # 1..20, default 10

tripDisplayMode: TripDisplayMode   # default TRIP_1
externalResetTarget: TripResetTarget # default TRIP_1
internalResetTarget: TripResetTarget # default TRIP_1
externalTripSource: TripChannel       # default TRIP_1
```

Nykyinen ylös/alas-toistoväli on 50 ms (20 Hz). Oikean navigointipainikkeen
uuden painalluksen suoja on 180 ms; vaihtopisteen kriittinen suoja säilyy
500 ms:ssa.

## SegmentOverride

```text
overrideType: ADDITIONAL_ORDER | ROAD_BREAK
startSegmentIndex: uint16
endPointIndex: uint16
replacementDurationSeconds: uint16
originalDefinitions: SegmentDefinition[]
acceptedClockTime: ClockTime
```

TK:n sallitut kestot ovat 660, 1260 ja 1860 sekuntia.

## EventRecord

```text
eventId: uint64
eventType: DomainEventType
clockTime: ClockTime
monotonicTime: MonotonicTime
stageIndex: uint16
segmentIndex: uint16
competitionTimeMs: int64
tIdealMs: int64
deltaMs: int64
physicalDistanceFixed: int64
stageDistanceFixed: int64
segmentDistanceFixed: int64
trip1DistanceFixed: int64
trip2DistanceFixed: int64
speedKmhFixed: int32
reverseActive: bool
payload: typed event payload
cancelled: bool
```

JAT-payload sisältää vähintään `arrivalClockTime`, `finalDeltaMs`, `StageResult`-tunnisteen ja JAT-tyypin.

## StageResult

```text
stageIndex: uint16
endPointType: JAT | FINISH_M
endClockTime: ClockTime
finalDeltaSeconds: int64
lateSeconds: uint64
earlySeconds: uint64
points: uint64
```


## ExternalTripState

```text
source: TripChannel
distanceFixed: int64
stateSequence: uint64
acknowledgedCommandId: optional<uint64>
linkHealthy: bool
```

Ulkoisen laitteen paikallinen `ExternalTripPrecision` ei kuulu pääkompun `PersistentSettings`-malliin. Ulkoinen laite tallentaa sen omaan asetusvarastoonsa.

## TripResetRequest

```text
channel: TripChannel
source: MAIN_TRIP1_BUTTON | MAIN_TRIP2_BUTTON | FOOT_RESET |
        MAIN_MENU | EXTERNAL_TRIP_DISPLAY | TEST
commandId: optional<uint64>
```

