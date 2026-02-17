# 9. Pisteytys ja tallennus

Pisteet lasketaan JAT- ja M-pisteillä.

## Pisteytyssäännöt

Muunna delta sekunneiksi:

- `deltaSeconds = trunc(delta_ms / 1000)` kohti nollaa

Erottele:

- `lateSeconds = max(0, -deltaSeconds)`
- `earlySeconds = max(0,  deltaSeconds)`

Pisteet:

- `points = lateSeconds * lateFactor + earlySeconds * earlyFactor`

Oletus:

- `lateFactor = 1` (myöhä: 1 s = 1 p)
- `earlyFactor = 3` (ennakko: 1 s = 3 p)

Kertoimet ovat valikosta parametroitavia myöhemmin.

## Tallennus

- Jokaisen jakson pisteet tallennetaan (jaksohistoria).
- Kilpailun aikana jaksojen pisteitä ei käytetä laskentaan enää jälkikäteen, vain katseluun.
- M:ssä näytetään kokonaispisteet.

Backlog: AT-pisteet (pisteiden tallennus ilman jakson pysäytystä).
