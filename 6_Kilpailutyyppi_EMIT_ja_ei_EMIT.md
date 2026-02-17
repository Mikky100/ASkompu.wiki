# 6. Kilpailutyyppi: EMIT ja ei-EMIT

Kilpailun alussa valitaan kilpailutyyppi, joka vaikuttaa JAT:n jälkeisiin vaihtoehtoihin ja mittauksen aloituskohtaan.

## Ei-EMIT

JAT:n jälkeen tarjotaan:

- ULA (kysy lähtöaika)
- ULA+2min (kysy lähtöaika, ihanne sisältää +2 min hyvityksen)

Ei-EMIT:ssä kilpailija voi olla liikkeellä ennen “oikeaa” aikaa. Tämä näkyy vain ennakkona.

## EMIT

EMIT-mallissa voidaan käyttää:

- AUTO+2min (ei kysytä lähtöaikaa; +2 min hyvitys)
- ULA (jos käytössä erillinen lähtöaika)

Tärkeä EMIT-tarkennus:

- ULA voi olla fyysinen leimasin, joka sijaitsee esim. 200 m päässä JAT-leimasimesta.
- JAT→ULA-siirtymän matkaa ei huomioida missään.
- EMIT-kilpailussa **matka- ja aikalaskenta jaksolle alkaa vasta ULA-ajasta**.

## Tasaminuuttiehdotus ULA-ajalle

Kun käyttäjä syöttää lähtöajan, laite ehdottaa tasaminuuttia:

- jos seuraava tasaminuutti on < 20 s päässä → ehdota sitä seuraavaa tasaminuuttia
- muuten ehdota seuraavaa tasaminuuttia

Minuuttia voi muuttaa ylös/alas.
