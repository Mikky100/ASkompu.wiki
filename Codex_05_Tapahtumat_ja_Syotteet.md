# Codex Developer Spec – 05 Syöte- ja tapahtumamalli

## ButtonEvent

- `buttonId` (UP/DOWN/LEFT/RIGHT/POINT/TRIP/TK/FOOTRESET)
- `eventType` (PRESS/RELEASE/LONG_REPEAT/LONG_START)
- `timestamp`

Pitkä painallus UP/DOWN:
- toteutus voi lähettää “repeat”-tapahtumia corelle tai hoitaa rullauksen UI:ssa; tärkeintä on, että UI-käytös vastaa speksiä.

## SpeedPulseEvent

- `pulseCount` (increment)
- `timestamp`

Portti voi myös muuntaa pulssit suoraan metreiksi ja lähettää `DistanceIncrementEvent(meters)`.

## TickEvent

- säännöllinen “aika etenee” (esim. 20–50 Hz)
- core käyttää vain `now`-aikaa; tick voi olla tyhjä, kunhan `now` päivittyy.
