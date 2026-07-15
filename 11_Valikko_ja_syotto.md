# 11. Valikko ja syöttö

## 11.1 Yhteinen navigointimalli

| Painike | Valikossa | Numerosyötössä |
|---|---|---|
| Ylös | edellinen kohta | kasvata arvoa |
| Alas | seuraava kohta | pienennä arvoa |
| Oikea | avaa tai hyväksy | seuraava kenttä tai hyväksy |
| Vasen | palaa | edellinen kenttä tai hylkää |
| Pitkä vasen | keskeytä toiminto ja palaa ajonäyttöön | sama, tarvittaessa vahvistuksella |

Ajonäytössä ylös avaa päävalikon viimeisestä ja alas ensimmäisestä kohdasta. Päävalikko kiertää. Erillistä Menu-, OK- tai Takaisin-painiketta ei ole.

## 11.2 Päävalikko

Vähimmäissisältö:

1. ajomääräys ja pistevälit
2. kellonaika ja lähtöajan korjaus
3. mittarikerroin ja mittis
4. jaksojen pisteet, kokonaispisteet ja tapahtumien katselu
5. näyttöasetukset
6. tripit ja ulkoisen tripnäytön lähde
7. painike- ja muut järjestelmäasetukset.

Näyttöasetukset:

- näyttöprofiili
- näyttöselitteet pois/päälle
- aikaeron muoto: sekunnit / minuutit ja sekunnit
- trip-tarkkuus: 1 m / 10 m / automaatti.

Automaattisen tripin rajat ovat toteutusparametreja. Ne MAY tulla myöhemmin edistyneeseen valikkoon.

### Ajomääräyksen tila ja avaaminen

- Laitteessa on normaalisti joko ei ajomääräystä tai yksi nykyinen ajomääräys.
- Ajomääräyksistä ei ylläpidetä oletuksena arkistoa eikä käyttäjä valitse useasta ajomääräyksestä aktiivista.
- Päävalikon `AJOMÄÄRÄYS` avaa yhtenäisen uuden ajomääräyksen luonnin, jos ajomääräystä ei ole.
- Jos ajomääräys on olemassa, `AJOMÄÄRÄYS` avaa sen pistevälien selaamisen ja muokkauksen.
- Uuden ajomääräyksen luonti on yksi jatkuva työnkulku. Kohdan 11.3 pistevälien syöttöä ei jaeta päävalikon irrallisiksi toiminnoiksi.
- Luonnin ensimmäinen vaihe valitsee `CompetitionType`-arvon `EMIT` tai `NON_EMIT`.
- Valittua `CompetitionType`-arvoa ei voi muuttaa ajomääräyksen luonnin tai myöhemmän muokkauksen aikana. Tyypin vaihtaminen edellyttää nykyisen luonnoksen tai ajomääräyksen korvaamista kokonaan alusta luotavalla ajomääräyksellä.
- `JatType` säilyttää nykyisessä datamallissa määritetyn merkityksensä eikä tarkoita `EMIT` / `NON_EMIT` -valintaa.


## 11.3 Pistevälien syöttö

Ennen ensimmäisen pistevälin syöttöä valitaan `CompetitionType`: `EMIT` tai `NON_EMIT`. Valinta lukitaan koko ajomääräykseen.

Pistevälien syöttö etenee järjestyksessä 1, 2, 3… Käyttäjä tuntee ajomääräyksestä vaihtopisteet, JAT:t, mittikset ja maalin.

### Vaihe A: määräystyyppi

- Oletus on `AIKA`.
- Ylös/alas vaihtaa `AIKA` ↔ `NOPEUS`.
- Oikea siirtyy arvoon.

### Vaihe B: arvo

| Tyyppi | Syöttö | Validointi | Ajonäyttö |
|---|---|---|---|
| `TIME` | minuutit ja sekunnit | 1–3599 s | `M:SS`, esimerkiksi `3:40` |
| `SPEED` | kokonaisluku | > 0 km/h | esimerkiksi `42` |
| `MITTIS` | kokonaiset metrit | > 0 m | ei ajonäytön pisteväliarvona |

- Kursori aloittaa vasemmanpuoleisesta muokattavasta numerosta.
- Ylös/alas muuttaa numeroa.
- Oikea siirtyy seuraavaan numeroon.
- Vasen palaa edelliseen numeroon tai määräystyyppiin.
- Pitkä ylös/alas käyttää yhtä parametroitavaa toistonopeutta.
- Nollamääräystä ei voi hyväksyä.

Syöttö voi käyttää kiinteitä numeropaikkoja, mutta katselu- ja ajonäkymä jättää minuutin etunollan pois.

### Vaihe C: jatkotoiminto

Viimeisen numeron jälkeen valitaan:

1. `SEURAAVA` (oletus)
2. `JAT`
3. `MITTIS`
4. `MAALI`, kun ajomääräys päätetään.

Oikea hyväksyy valinnan. `JAT` avaa [kilpailutyypin](6_Kilpailutyyppi_EMIT_ja_ei_EMIT) mukaiset parametrit. `MITTIS` luo seuraavaksi erityisen `MITTIS`-segmentin ja avaa referenssimatkan syötön.

## 11.4 Ajomääräyksen muokkaus

- Ennen kilpailua muokkaus alkaa ensimmäisestä pistevälistä.
- Kilpailun aikana muokkaus alkaa aktiivisesta pistevälistä.
- Yksittäinen aktiivinen tai tuleva pisteväli voidaan korjata.
- Hyväksytty muutos jää voimaan eteenpäin siirryttäessä.
- Pitkä vasen hylkää vain keskeneräisen pistevälimuutoksen kilpailun aikana.
- Jos keskeneräisessä ajomääräyksessä ei ole maalia, pitkä vasen kysyy keskeytyksen: vasen = ei, oikea = kyllä.
- Pistevälit selataan ylös/alas. Näkymä avautuu ennen kilpailua ensimmäiseen ja kilpailun aikana aktiiviseen pisteväliin.
- Oikea avaa valitun pistevälin muokkaukseen.
- Vasen palaa selausnäkymästä tai peruuttaa keskeneräisen muokkauksen navigointimallin mukaisesti.

## 11.5 JAT-lähtöajan syöttö

- Näytetään ehdotettu `HH:MM:00`.
- Kursori on minuuteissa.
- Ylös/alas muuttaa aikaa yhden minuutin ja tunnit vaihtuvat ylivuodossa.
- Oikea hyväksyy, paitsi `EMIT_JAT_OFFSET`, jossa vaihtopiste hyväksyy.
- Vasen hylkää muutoksen.
- Näytöllä MAY näkyä pienempänä nykyinen kellonaika, JAT-tuloaika ja lopullinen aikaero.
- Hyväksymisen jälkeen JAT-tuloaika poistuu näytöltä.

## 11.6 Lisämääräys ja tiekatko

Vaihtopisteen pitkä painallus avaa `LISÄMÄÄRÄYS` / `TIEKATKO` -valinnan. Ylös/alas vaihtaa, oikea avaa ja vasen peruuttaa. Varsinaiset säännöt ovat sivulla [Lisämääräys ja tiekatko](12_Tiekatko_TK).


## 11.7 Tripit ja ulkoinen tripnäyttö

Trip-valikon vähimmäissisältö:

1. `NOLLAA TRIP 1`
2. `NOLLAA TRIP 2`
3. `ULKOINEN TRIP: TRIP 1 / TRIP 2`

- Pääkompun erillinen Trip 1 -painike nollaa aina vain Trip 1:n.
- Pääkompun erillinen Trip 2 -painike nollaa aina vain Trip 2:n.
- Painikkeiden toiminta ei vaihdu avoinna olevan näkymän mukaan.
- Trip 2:n nollaus ei kuulu JAT-automaatioon.
- Ulkoisen näytön nollauspyyntö sisältää kanavan. Pääkompu nollaa vain pyynnössä nimetyn tripin.
- Ulkoisen näytön paikallista 1 m / 10 m tarkkuutta ei aseteta pääkompun valikosta.

## 11.8 Tarkennukset 2026-07-16

Tämä kohta on uudempi tarkennus kohtiin 11.2–11.4. Aiemmat kohdat säilytetään
historiallisen ristiriidan näkyvyyden vuoksi.

### Päävalikko

- `AJOMÄÄRÄYS` avaa luonnin tai nykyisen ajomääräyksen selauksen.
- `KELLO` avaa kellonajan muokkauksen suoraan päävalikosta.
- `KERROIN` avaa mittarinkertoimen muokkauksen suoraan päävalikosta.
- Erillistä `LÄHTÖAJAN KORJAUS` -valintaa ei näytetä päävalikossa.
- Erillistä `MITTIS`-valintaa ei näytetä kertoimen yhteydessä, koska mittis on
  ajomääräyksen pisteväli.

Ajomääräyksen selaus alkaa kilpailun lähtöajasta muodossa `LÄHTÖ HH:MM`.
Ylös/alas siirtyy lähtöajan ja pistevälien välillä. Pistevälin oikea avaa sen
muokkaukseen; lähtöaika on tässä näkymässä tieto.

### Pistevälien syötön tarkennus

- Määräystyyppi valitaan joukosta `AIKA`, `NOPEUS`, `MITTIS`.
- `NOPEUS` on kaksinumeroinen kokonaisluku 1–99 km/h.
- `MITTIS` sisältää samalle pistevälille sekä 1000–9999 metrin
  referenssimatkan että TIME-muotoisen ajoajan 1–3599 sekuntia.
- MITTIS-syötössä annetaan ensin metrit ja heti niiden jälkeen saman
  pistevälin ajoaika. MITTIS-ajaksi ei voi valita SPEED-määräystä.
- MITTIS ei ole jatkotoiminto. Jatkotoiminnot ovat `SEURAAVA`, `JAT` ja
  `MAALI`.
- Ajomääräyksen selauksessa MITTIS-rivi näyttää sekä referenssimatkan että
  syötetyn ajan, myös silloin kun MITTIS on viimeinen pisteväli.
- Ensimmäinen pisteväli esitetään `L-1` ja maali päätepisteenä `M`, esimerkiksi
  `3-M`.

JAT-valintojen käyttöliittymätekstit ovat `JAT+AIKA`, `JAT+MLA` ja `JAT+ULA`.
Domainin `JatType`-tunnisteita ei muuteta.

### Tekstin väri

Näyttöasetuksissa on `TEKSTIN VÄRI`, jonka arvot ovat `VALKOINEN` (oletus),
`PUNAINEN` ja `VIHREÄ`. Valinta vaihtaa kaikki käyttöliittymän elementit, jotka
oletusprofiilissa piirretään valkoisina. Semanttiset korostusvärit, virheväri ja
himmeät/pois käytöstä olevat tekstit säilyttävät oman merkityksensä.
