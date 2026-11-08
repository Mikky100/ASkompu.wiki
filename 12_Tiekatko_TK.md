# 12. Lisämääräys ja tiekatko

Lisämääräys ja tiekatko korvaavat aktiivisen tai tulevan pistevälialueen alkuperäisen TIME/SPEED-laskennan yhdellä TIME-määräyksellä. Ne eivät muuta tapahtumahistoriaa ennen valittua alkupistettä.

## 12.1 Avaaminen

Vaihtopistenapin pitkä painallus avaa valinnan:

1. `LISÄMÄÄRÄYS` (oletus)
2. `TIEKATKO`.

Ylös/alas vaihtaa valintaa, oikea avaa ja vasen peruuttaa. Pitkä painallus ei muodosta vaihtopistettä. Erillistä TK-nappia ei ole.

## 12.2 Lisämääräys ja lisäajo-ohje

AKK:n säännöissä lisämääräys ja lisäajo-ohje ovat eri ajomääritteitä.
ASkompussa ne syötetään kuitenkin samalla `LISÄMÄÄRÄYS`-toiminnolla, koska
molemmissa käyttäjä korvaa paperissa ilmoitetun alueen alkuperäisen laskennan
annetulla ajoajalla. Tämä käyttöliittymän yhteinen toiminto ei muuta
kilpailusääntöjen mukaista eroa eikä sitä, missä tilanteessa kumpaakin ohjetta
saa käyttää.

- Lisämääräys tai lisäajo-ohje korvaa valitun pistevälin tai pistevälialueen ajoajalla.
- Ajoaika on 1–3599 sekuntia ja näytetään muodossa `M:SS`.
- `0:00` ei kelpaa.
- Alku voi olla aktiivisen tai tulevan pistevälin alku.
- Loppu on valittu myöhempi piste, mutta ei seuraavan JAT:n tai maalin jälkeen.
- Muutos ei saa alkaa aktiivista pisteväliä edeltävästä menneisyydestä.
- Jos aktiivinen pisteväli muuttuu, aikaero lasketaan heti uudelleen tallennetusta alkupisteen ajasta ja matkasta.
- Tulevaa jaksoa koskeva laajempi muutos tehdään normaalina ajomääräyksen muokkauksena.

## 12.3 Tiekatko

Syöttövirta:

1. Valitaan korvaava ajoaika 11, 21 tai 31 minuuttia; oletus on 11.
2. Näytetään aktiivisen pistevälin alku, esimerkiksi `33-34`.
3. Alkupiste on aina aktiivisen pistevälin alku.
4. Ylös/alas valitsee loppupisteen.
5. Loppupiste ei saa olla seuraavan JAT:n tai maalin jälkeen.
6. Oikea hyväksyy ja vasen peruuttaa.

TK alkaa aktiivisen pistevälin tallennetusta alkupisteestä ja korvaa valitun alueen yhdellä TIME-määräyksellä. Se voi siten korvata myös jo käynnissä olevan SPEED-määräyksen.

Kompu käsittelee vain laskennan ja tapahtumalokin. Se ei käsittele tiekatkon syytä, kilpailukorttia tai kilpailunjärjestäjälle tehtävää ilmoitusta.

## 12.4 Laskenta ja tallennus

- Korvaava ihanneaika on täsmälleen valittu 11, 21 tai 31 minuuttia.
- Alueen alkuperäisiä määräyksiä ei käytetä aikaerolaskennassa hyväksymisen jälkeen.
- Hyväksyntä tallentaa alkuperäiset ja uudet määräykset, alku- ja loppupisteen sekä hyväksyntäajan.
- Aktiivisen alueen aikaero lasketaan uudelleen tallennetusta alkupisteestä.
- JAT tai maali päättää alueen viimeistään kyseisessä pisteessä.

Vanha automaattinen 11 → 21 → 31 minuutin eskalointimalli ei kuulu tähän määrittelyyn; käyttäjä valitsee tavoiteajan hyväksynnässä.
