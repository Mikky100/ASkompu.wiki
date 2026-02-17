# 5. Tilat ja jakson kulku

Toteutus voi käyttää eksplisiittistä tilakonetta, mutta tässä määritellään käyttäytyminen.

## Lähtö (L)

- L:ssä ei paineta vaihtopistenappia.
- Ennen lähtöaikaa pistenäyttö voi näyttää `+sek` lähtöaikaan.
- Lähtöhetkellä (kello == lähtöaika) jakso käynnistyy.

## Jakson aikapoikkeama (kumulatiivinen)

Jakson sisällä myöhä/ennakko on kumulatiivinen koko jakson ajalta. Se ei nollaudu pisteväleittäin.

## Vaihtopistepainallus (normaali vaihtopiste)

- Painallus vaihtaa pistevälin seuraavaan ja samalla “lukitsee” edellisen vaihtopisteen tapahtumahistoriaan.
- Pistenäyttö jatkaa jakson kumulatiivisena.

## JAT (jakso-aikatarkastus)

JAT:ssa vaihtopistenappi:

1) päättää viimeisen pistevälin  
2) laskee ja tallentaa jakson pisteet  
3) pysäyttää jakson laskennan  
4) siirtyy seuraavan jakson lähtölogiikkaan (ULA / ULA+2min / AUTO+2min)

## M (maali)

M toimii kuten JAT, mutta:
- kilpailu päättyy
- uutta jaksoa ei aloiteta
- näytetään kokonaispisteet

## Lähtöajan syöttö JAT:lla: “odotus kuuluu jaksoon”

Kun JAT:lla syötetään seuraavan jakson lähtöaika ja se hyväksytään:

- laite alkaa heti muodostaa seuraavan jakson deltaa jo ennen lähtöhetkeä (“ennakko vähenee odottaessa”)
- kun lähtöaika saavutetaan/ylitetään, laskenta jatkuu saumattomasti

### Lähtöaika jo mennyt ohi syöttöhetkellä

Jos käyttäjä syöttää lähtöajan liian myöhään (lähtöaika < nykyhetki):

- jakso katsotaan alkaneeksi annetulla lähtöajalla
- pistenäyttö hyppää välittömästi myöhälle
- mitään armahdusta ei tehdä
