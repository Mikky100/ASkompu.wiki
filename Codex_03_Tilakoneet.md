# Codex Developer Spec – 03 Tilakoneet

## Päätilat (konseptitaso)

- `IDLE` (ennen lähtöä / odotus)
- `RUNNING` (jakso käynnissä)
- `STOPPED_AT_JAT` (jakso päättynyt JAT:ssa)
- `WAIT_START` (lähtöaika syötetty, odotetaan ja delta elää)
- `FINISHED` (M painettu)

Tilat voidaan yhdistää toteutuksessa, mutta käyttäytyminen pitää säilyä.

## TK-tila (ortogonaalinen)

TK on “mode”, joka voi olla aktiivinen RUNNING-tilassa:

- `TK_OFF`
- `TK_ON(target=11)`
- `TK_ON(target=21)`
- `TK_ON(target=31)`

TK eskaloituu automaattisesti, kun tavoiteaika loppuu ja oltaisiin myöhässä.

## Siirtymien avainsäännöt

- L:ssä ei painallusta. RUNNING alkaa kellon mukaan.
- Vaihtopistepainallus:
  - jos NORMAL → seuraava segmentti
  - jos JAT → STOPPED_AT_JAT + pisteet talteen + freeze
  - jos M → FINISHED + pisteet talteen + freeze + total
- Lähtöajan hyväksyntä JAT:lla:
  - siirtyy WAIT_START, jossa delta alkaa elää heti.
- Jos lähtöaika on jo mennyt:
  - delta hyppää myöhälle välittömästi.
