# 8. Laskentamallit

## Yleistä

Jakson aikana ylläpidetään:

- `t_real` = toteutunut aika (ms)
- `t_ideal` = ihanneaika (ms)

Pistenäytön erotus:

- `delta_ms = t_ideal_ms - t_real_ms`

Sekuntitarkkuus ilman pyöristystä:

- `deltaSeconds = trunc(delta_ms / 1000)` kohti nollaa  
  (desimaalit pois, ei pyöristystä)

## TIME-pisteväli

TIME-pistevälillä ihanne muodostuu ajomääräyksen mukaisesta kestosta.

- Ajomääräys antaa pistevälille keston `T` (sekunteina).
- Jakson ihannepisteen tavoite kasvaa `+T`.

Pistenäytön logiikka vastaa: “pistevälin alussa +T, lopussa 0” (jos ihanteessa), mutta kumulatiivisesti jakson alusta.

## SPEED-pisteväli

SPEED-pistevälillä ajomääräys antaa keskinopeuden `V` km/h.

- Sisäinen pistevälimatka: `s_segment` (metreinä)
- Ihanneaika kyseiselle pistevälille:
  - `t_ideal_segment_s = s_segment * 3.6 / V`

Jakson ihanne:

- `t_ideal = t_ideal_before_segment + t_ideal_segment`

Pistenäyttö:

- `delta = t_ideal - t_real`

## JAT:n jälkeinen “odotus kuuluu jaksoon”

Kun lähtöaika hyväksytään, deltaa aletaan laskea heti (ennakko vähenee odottaessa). Jos lähtöaika on mennyt ohi, myöhä näkyy heti.
