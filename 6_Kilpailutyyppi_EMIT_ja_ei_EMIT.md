# 6. Kilpailutyyppi: EMIT ja ei-EMIT

Kilpailutyyppi valitaan ennen kilpailua. Se määrää JAT-alueen lähtötavan sekä ajan ja matkan fyysisen nollapisteen.

## 6.1 Ei-EMIT

Ei-EMIT-kilpailussa käytetään tavallisesti miehitettyä JAT:ia:

- kompu ehdottaa 20 sekunnin säännön täyttävää tasaminuuttia
- käyttäjä muokkaa asemalta saatua lähtöaikaa
- oikea hyväksyy ajan
- kilpailija saa olla liikkeellä ennen lähtöaikaa; tämä näkyy aikaerossa ennakkona ja matka huomioidaan laskennassa.

Ajomääräys MAY sisältää lähtöaikaan lisättävän hyvitysajan. Hyvitys tallennetaan JAT-määrityksen parametrina, ei erillisenä käyttöliittymätilana.

## 6.2 EMIT-JAT ja lisäaika

- Ajomääräys määrittelee lisäajan, esimerkiksi kaksi minuuttia.
- Uusi lähtöaika on tarkka JAT-tuloaika plus lisäaika. Sekunnit säilyvät ja
  laskenta kiertää oikein vuorokauden yli.
- Kompu hyväksyy ajan automaattisesti JAT-painalluksesta. Käyttäjä ei muokkaa
  eikä vahvista aikaa eikä paina vaihtopistettä uudelleen.
- Jakson ja tripin fyysinen nollapiste on JAT.

## 6.3 EMIT-JAT + EMIT-MLA

- Kompu ehdottaa tasaminuuttia.
- JAT:n ja MLA:n välinen matka on jaksojen ulkopuolista JAT-aluetta.
- MLA:lta saatu aika muokataan ja hyväksytään oikealla MLA-pisteessä.
- Jakson ajan ja matkan fyysinen nollapiste on MLA-piste.

## 6.4 EMIT-JAT + EMIT-ULA

- Kompu ehdottaa tasaminuuttia, jonka pitää olla vähintään 20 sekuntia JAT-painalluksesta.
- Minuutteja voi siirtää eteenpäin esimerkiksi jonotilanteessa.
- Aika hyväksytään oikealla ULA-pisteessä.
- JAT:n ja ULA:n välinen matka on jaksojen ulkopuolista JAT-aluetta.
- Jakson ajan ja matkan fyysinen nollapiste on ULA-piste.

## 6.5 Yhteenveto

| JAT-tyyppi | Ehdotuksen perusta | Hyväksyntä | Jakson fyysinen nollapiste |
|---|---|---|---|
| `MANNED_JAT` | 20 s -säännön tasaminuutti | oikea | JAT |
| `EMIT_JAT_OFFSET` | tarkka tuloaika + lisäaika | automaattinen | JAT |
| `EMIT_MLA` | tasaminuutti | oikea MLA:ssa | MLA |
| `EMIT_ULA` | vähintään 20 s JAT:sta | oikea ULA:ssa | ULA |

Takautuva lähtöajan korjaus ei siirrä fyysistä nollapistettä eikä nollaa tripiä uudelleen. Core laskee aikaeron uudelleen tallennetusta tapahtuma- ja matkahistoriasta.
