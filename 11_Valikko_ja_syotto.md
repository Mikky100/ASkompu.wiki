# 11. Valikko ja syöttö

Valikon kautta syötetään:

- pistevälien määritykset (TIME/SPEED) sekä JAT ja mittis
- kellonaika
- matkamittauksen kalibrointikerroin (ja mittis-päivitys)
- jaksojen pisteet ja kokonaispisteet
- myöhemmin muita asetuksia

## Pistevälien syöttö – UI-virta

Syöttö tehdään järjestyksessä 1,2,3… ja käyttäjä tietää ajomääräyksestä, mitkä pisteet ovat JAT.

### Vaihe 1: Aika vai nopeus

Laite ehdottaa ensin **AIKA**. Ylös/alas vaihtaa **NOPEUS**-tilaan.

Valittu teksti jää ruutuun ja sen oikealle puolelle tulee:

- AIKA: `00:00`
- NOPEUS: `00`

### Vaihe 2: Numerosyöttö

- Kursori aloittaa vasemmanpuoleisesta numerosta.
- Ylös/alas muuttaa numeroa.
- Oikea siirtää seuraavaan numeroon.
- Vasen palaa edelliseen kenttään (ja edelleen taaksepäin).

Pitkä painallus ylös/alas: nopeampi rullaus (yksi taso, parametroitava).

### Vaihe 3: Valinta numerosyötön jälkeen

Kun viimeinen numero on ohitettu, tarjotaan valinta:

- oletus: **Seuraava**
- alas: **JAT**
- alas: **Mittis**
(ylös vastaavasti takaisin)

Hyväksyntä oikealla:

- Seuraava → syötä seuraava pisteväli
- JAT → siirry JAT:n jälkeiseen valintaan
- Mittis → syötä mittiksen matka metreinä (näyttö `0000`, sama kursorimalli)

### 0-esto

- `00:00` ja `00` km/h ei saa hyväksyä (estetään syöttövirhe).
- Myös mittiksen `0000` estetään.

## JAT:n jälkeinen valinta

Kilpailutyypin mukaan:

- EMIT: AUTO+2min / ULA
- ei-EMIT: ULA / ULA+2min

ULA-aika syötetään ja laite ehdottaa tasaminuuttia (20 s -säännön mukaan).

## Asetettujen arvojen selailu

Kun syöttö on valmis:

- käyttäjä voi selata asetettuja arvoja (read-only)
- vasen palaa tarvittaessa muokkaustilaan (toteutuskohtainen, mutta periaate: selailu on mahdollista)
