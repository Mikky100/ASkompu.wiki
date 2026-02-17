# Codex Developer Spec – 07 Pisteytys

JAT/M hetkellä:

- `lateSeconds = max(0, -deltaSeconds)`
- `earlySeconds = max(0,  deltaSeconds)`
- `points = lateSeconds*lateFactor + earlySeconds*earlyFactor`

Tallennus:
- `StageResult(stageIndex, points, lateSeconds, earlySeconds, endTimestamp)`
- `TotalPoints = sum(StageResult.points)`

M:ssä näytä TotalPoints.
