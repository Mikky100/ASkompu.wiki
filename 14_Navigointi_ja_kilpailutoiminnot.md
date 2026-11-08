# 14. Käyttökulut – koottu määrittely

Tämä sivu antaa nopean kokonaiskuvan. Normatiiviset arvot ja poikkeukset ovat linkitetyillä aihekohtaisilla sivuilla.

## 14.1 Käynnistys

1. Laite käynnistyy ja lukee [pysyvät asetukset](10_Mittis_ja_kalibrointi#103-pysyvät-asetukset).
2. Ensimmäisellä käyttökerralla asetetaan kellonaika.
3. Laite avaa [ajonäytön](4_Naytto_kilpailutila#42-ajonäytön-widgetit).
4. Näytön sammuttaminen ei pysäytä laskentaa.

## 14.2 Ajomääräyksen valmistelu

1. Uuden ajomääräyksen alussa valitaan käyttöliittymässä `EI EMIT` (oletus) tai `EMIT`. `EI EMIT` vastaa teknistä arvoa `CompetitionType::NON_EMIT`. Valintaa ei voi muuttaa aloittamatta ajomääräystä alusta.
2. Syötetään pistevälit järjestyksessä TIME-, SPEED- tai MITTIS-määräyksinä. MITTIS sisältää saman pistevälin referenssimatkan ja ajoajan. Pistekohtaiset `JatType`-valinnat säilyttävät datamallissa määritetyn merkityksensä.
3. Merkitään JAT:t, mittikset ja maali.
4. Validoidaan, ettei nolla-arvoja ole ja että maali on määritelty.

Katso [Valikko ja syöttö](11_Valikko_ja_syotto) sekä [Kilpailutyyppi](6_Kilpailutyyppi_EMIT_ja_ei_EMIT).

### Olemassa olevan ajomääräyksen avaaminen

Kun päävalikon `AJOMÄÄRÄYS` avataan ja ajomääräys on olemassa, laite kysyy
aina ensin `UUSI AJOMÄÄRÄYS` (oletus) tai `MUOKKAA AJOMÄÄRÄYS`, myös
`IDLE`-tilassa. Ylös/alas vaihtaa valintaa, oikea vahvistaa ja vasen peruuttaa
takaisin päävalikkoon. `UUSI AJOMÄÄRÄYS` aloittaa nykyisen ajomääräyksen
korvaavan uuden ajomääräyksen kilpailutyypin valinnasta. `MUOKKAA AJOMÄÄRÄYS`
avaa `LÄHTÖAIKA` / `JAKSO [n]` -valinnan. Jakson avaamisen jälkeen ylös/alas
selaa vain valitun jakson pistevälejä ja viimeisessä pistevälissä alas palaa
jakson valintaan samoin kuin vasen. Valintaikkuna ei
itsessään muuta kilpailun tilaa tai aktiivista ajomääräystä.

## 14.3 Pistevälin ajo

- Trip ja aikaero ovat tärkeimmät arvot.
- Pisteväliwidget näyttää nykyisen suurempana ja seuraavan pienempänä: esimerkiksi `5-6 42` ja `6-7 3:40`.
- Vaihtopisteen lyhyt vapautus aktivoi seuraavan pistevälin.
- Aikaero ei nollaudu pisteväleittäin.
- Normaali vaihtopiste voidaan perua vasemmalla noin kolmen sekunnin ajan.
- Muulloin Vasen kytkee SPEED-välin manuaalisen miinustuksen päälle tai pois.
- Oikea avaa 10 sekunnin askelin tehtävän `AIKA+-`-korjauksen; Oikea hyväksyy
  ja Vasen peruu.

Katso [Näyttö ja käyttöliittymä](4_Naytto_kilpailutila), [Tilat](5_Tilat_ja_jakson_kulku) ja [Laskenta](8_Laskentamallit).

## 14.4 AT

1. AT-painikkeen vapautus tallentaa tapahtuman.
2. Painallushetken aika korvaa väliaikaisesti aikaeron näytöllä.
3. Pisteväli, jakso, matka ja aikaero jatkavat muuttumista.
4. AT-ajan ollessa näkyvissä seuraava AT-painallus piilottaa sen muuttamatta
   tapahtumalokia. Seuraava painallus luo taas uuden AT-tapahtuman.
5. Näyttö poistuu määritellyn näyttömatkan jälkeen.

Katso [AT:n tilasäännöt](5_Tilat_ja_jakson_kulku#55-at) ja [tapahtumaloki](9_Pisteytys_ja_tallennus).

## 14.5 JAT

1. Vaihtopistepainallus päättää jakson.
2. Painallushetken kellonaika tallennetaan tuloajaksi ja jäädytetään näytölle.
3. Jo näkyvä aikaero jäädytetään jakson lopputulokseksi.
4. Tuloaika näytetään normaalikelloa vahvempana; ihanneaikaa ei näytetä.
5. Tulosvaiheen jälkeen muodostetaan seuraavan jakson lähtöaika.
6. Muokattavissa JAT-tyypeissä käyttäjä muuttaa minuutteja ja hyväksyy ajan
   JAT-tyypin määräämällä painikkeella.
7. Valmistunut jakso nollataan, mutta uuden jakson aika alkaa elää heti
   hyväksyttyyn lähtöaikaan suhteutettuna. Tuleva lähtö näkyy ennakkona,
   mennyt lähtö välittömänä myöhänä; pisteväli vaihtuu lähtöhetkellä.
8. Yhden leiman EMITin `JAT+AIKA` laskee ja hyväksyy tarkan tuloajan sekä
   ajomääräyksen lisäminuutit automaattisesti. Tulosoverlay ei pysäytä uuden
   jakson kelloa.

Katso [JAT-tila](5_Tilat_ja_jakson_kulku#56-jat), [JAT-näyttö](4_Naytto_kilpailutila#45-jat-tulos) ja [JAT-tyypit](6_Kilpailutyyppi_EMIT_ja_ei_EMIT).

## 14.6 Lisämääräys, lisäajo-ohje ja tiekatko

1. Pitkä vaihtopistepainallus avaa `LISÄMÄÄRÄYS` / `TIEKATKO` -valinnan eikä muodosta vaihtopistettä.
2. Kilpailussa saatu lisämääräys tai lisäajo-ohje syötetään samalla
   `LISÄMÄÄRÄYS`-toiminnolla valitsemalla paperissa annettu korvaava aika ja
   pistevälialue.
3. Tiekatkossa valitaan korvaava aika 11, 21 tai 31 minuuttia ja loppupiste.
4. Aktiivinen alue lasketaan uudelleen tallennetusta alkupisteestä.
5. Muutos ja alkuperäiset arvot tallennetaan tapahtumalokiin.

Katso [Lisämääräys ja tiekatko](12_Tiekatko_TK).

## 14.7 Maali

1. Maalin vaihtopistepainallus päättää viimeisen pistevälin ja jakson.
2. Tuloaika ja aikaero jäädytetään kuten JAT:ssa.
3. Jakson pisteet ja kokonaispisteet tallennetaan.
4. Uutta lähtöaikaa ei ehdoteta.
5. Maalituloksessa näytetään `MAALI`, vaihtopisteen jäädytetty kellonaika `HH:MM:SS` ja kokonaispisteet `YHTEENSÄ n`.
6. Vasen tai oikea kuittaa maalituloksen ja palauttaa normaalin perusnäkymän. Tallennetut tulokset ja tapahtumat säilyvät katseltavina.

## 14.8 Painikkeet yhdellä silmäyksellä

| Tilanne | Ylös/alas | Vasen | Oikea | Vaihtopiste |
|---|---|---|---|---|
| Ajonäyttö | avaa valikko | peruu tuoreen pisteen; muuten SPEED-miinustus | avaa `AIKA+-`-korjauksen käynnissä olevalla jaksolla | lyhyt: piste; pitkä: lisämääräys/TK |
| `AIKA+-` | muuttaa ±10 s | peruu | hyväksyy | ei toimintoa |
| Valikko | selaa | palaa | avaa/hyväksyy | ei yleistoimintoa |
| Ajomääräysvalinta (aina olemassa olevalle ajomääräykselle) | vaihtaa uusi/muokkaa | palaa muuttamatta | vahvistaa valinnan | ei toimintoa |
| Numerosyöttö | muuttaa | edellinen/hylkää | seuraava/hyväksyy | vain erikseen määritellyissä JAT-tiloissa |
| Maalituloksen kuittaus | ei toimintoa | palaa perusnäkymään | palaa perusnäkymään | ei toimintoa |
