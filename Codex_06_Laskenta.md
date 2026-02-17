# Codex Developer Spec – 06 Laskenta (core)

## Delta ja sekunnit

- `delta_ms = t_ideal_ms - t_real_ms`
- näyttö/pisteytys: `deltaSeconds = trunc(delta_ms/1000)` kohti nollaa

## TIME

TIME-segmentti kasvattaa jakson tavoiteaikataulua.

Suositus:
- pidä `idealTargetAtNextPoint_ms` ja päivitä se segmentin perusteella
- delta = `idealTargetAtCurrentPointEnd - t_real_now`

## SPEED

SPEED-segmentti käyttää sisäistä `segmentDistance_m`:

- `t_ideal_segment_s = segmentDistance_m * 3.6 / V`
- `t_ideal = t_ideal_before_segment + t_ideal_segment`

## WAIT_START (odotus kuuluu jaksoon)

Kun startTime hyväksytään:
- jos now < startTime: delta on positiivinen ja vähenee ajan myötä
- jos now > startTime: delta on negatiivinen heti

## EMIT-ULA start portti

EMIT:ssä stageStartClockTime = ULA-aika (tai leimasimen aika).  
Ennen sitä tapahtuvat pulssit eivät kerrytä `segmentDistance_m`.
