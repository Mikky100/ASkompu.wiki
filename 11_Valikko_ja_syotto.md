# 11. Valikko ja syöttö

## 11.1 Yhteinen navigointimalli

| Painike | Valikossa | Numerosyötössä |
|---|---|---|
| Ylös | edellinen kohta | kasvata arvoa |
| Alas | seuraava kohta | pienennä arvoa |
| Oikea | avaa tai hyväksy | seuraava kenttä tai hyväksy |
| Vasen | palaa | edellinen kenttä tai hylkää |
| Pitkä vasen | keskeytä toiminto ja palaa ajonäyttöön | sama, tarvittaessa vahvistuksella |

Ajonäytössä ylös avaa päävalikon viimeisestä ja alas ensimmäisestä kohdasta. Päävalikko kiertää. Erillistä Menu-, OK- tai Takaisin-painiketta ei ole. Näytöllä on kolme valikkoriviä kerrallaan; vieritys pitää valitun kohdan näkyvissä.

Numerosyötössä aktiivinen kenttä merkitään samanvärisillä hakasuluilla. Kellonajan esityksiä ovat esimerkiksi `[07]:05` ja `07:[05]`. Ajomääräyksen numero- ja valintanäkymät käyttävät näytön vapaata tilaa mahdollisimman suureen tekstiin.

## 11.2 Päävalikko

Vähimmäissisältö:

1. ajomääräys ja pistevälit
2. `KELLO`, joka avaa kellonajan muokkauksen suoraan
3. `KERROIN`, joka avaa mittarinkertoimen muokkauksen suoraan
4. jaksojen pisteet, kokonaispisteet ja tapahtumien katselu
5. näyttöasetukset
6. tripit ja ulkoisen tripnäytön lähde
7. painike- ja muut järjestelmäasetukset (`JÄRJESTELMÄ`)
8. `SAMMUTA NÄYTTÖ`.

`SAMMUTA NÄYTTÖ` on tarkoituksella heti `JÄRJESTELMÄ`-kohdan jälkeen
päävalikon viimeisenä kohtana. Ajonäkymässä ylös avaa sen suoraan ensimmäiseksi.
Toiminto sammuttaa vain taustavalon; laskenta ja tapahtumien käsittely jatkuvat,
ja mikä tahansa painike herättää näytön.

`JÄRJESTELMÄ -> PAINIKEASETUKSET` sisältää istuntokohtaisen valinnan
`VIRTAPAINIKE: POIS / PÄÄLLE`. Oletus on jokaisen käynnistyksen jälkeen `POIS`,
eikä valintaa tallenneta pysyvästi. Kun valinta on päällä, fyysinen valokytkin
ohjaa näyttöä; kun se on pois, kytkin ei sammuta näyttöä.

Näyttöasetukset:

- kirkkaus: 10–100 %, 10 prosenttiyksikön askelin
- tekstin väri: valkoinen / punainen / vihreä.
- näyttöselitteet pois/päälle.
- valikkojen ja selitteiden kirjaisinkoko: pieni / keskikokoinen / suuri.

Tekstin värin oletus on valkoinen. Valinta vaihtaa kaikki käyttöliittymän
tekstit ja korostukset yhtenäisesti valkoisiksi, punaisiksi tai vihreiksi.
Kirkkaus, tekstin väri, näyttöselitteet ja kirjaisinkoko tallennetaan pysyvästi vasta oikealla
hyväksyttäessä; vasen hylkää keskeneräisen muutoksen.

### Ajomääräyksen tila ja avaaminen

- Laitteessa on normaalisti joko ei ajomääräystä tai yksi nykyinen ajomääräys.
- Ajomääräyksistä ei ylläpidetä oletuksena arkistoa eikä käyttäjä valitse useasta ajomääräyksestä aktiivista.
- Päävalikon `AJOMÄÄRÄYS` avaa yhtenäisen uuden ajomääräyksen luonnin, jos ajomääräystä ei ole.
- Jos ajomääräys on olemassa, `AJOMÄÄRÄYS` avaa aina ensin valinnan `UUSI AJOMÄÄRÄYS` / `MUOKKAA AJOMÄÄRÄYS`, myös kilpailun `IDLE`-tilassa. Oletus on `UUSI AJOMÄÄRÄYS`.
- Ylös/alas vaihtaa valintaa, oikea vahvistaa ja vasen palaa päävalikkoon muuttamatta ajomääräystä.
- `MUOKKAA AJOMÄÄRÄYS` avaa nykyisen ajomääräyksen selaamisen ja muokkauksen. `UUSI AJOMÄÄRÄYS` aloittaa korvaavan ajomääräyksen luonnin kilpailutyypin valinnasta.
- Pelkkä valintaikkunan avaaminen tai valinnan vaihtaminen ei muuta aktiivista ajomääräystä eikä kilpailun tilaa.
- Uuden ajomääräyksen luonti on yksi jatkuva työnkulku. Kohdan 11.3 pistevälien syöttöä ei jaeta päävalikon irrallisiksi toiminnoiksi.
- Luonnin ensimmäinen vaihe näyttää vaihtoehdot `EI EMIT` (oletus) ja `EMIT`. Teknisen datamallin arvot säilyvät `CompetitionType::NON_EMIT` ja `CompetitionType::EMIT`.
- Valittua `CompetitionType`-arvoa ei voi muuttaa ajomääräyksen luonnin tai myöhemmän muokkauksen aikana. Tyypin vaihtaminen edellyttää nykyisen luonnoksen tai ajomääräyksen korvaamista kokonaan alusta luotavalla ajomääräyksellä.
- `JatType` säilyttää nykyisessä datamallissa määritetyn merkityksensä eikä tarkoita `EMIT` / `NON_EMIT` -valintaa.


## 11.3 Pistevälien syöttö

Ennen ensimmäisen pistevälin syöttöä valitaan käyttöliittymässä `EI EMIT` (oletus) tai `EMIT`. `EI EMIT` tallennetaan arvona `CompetitionType::NON_EMIT`. Valinta lukitaan koko ajomääräykseen. Sen jälkeen syötetään kilpailun lähtöaika `HH:MM`, joka tallennetaan ajomääräykseen.

Pistevälien syöttö etenee järjestyksessä 1, 2, 3… Käyttäjä tuntee ajomääräyksestä vaihtopisteet, JAT:t, mittikset ja maalin.

### Vaihe A: määräystyyppi

- Oletus on `AIKA`.
- Ylös/alas vaihtaa `AIKA` ↔ `NOPEUS` ↔ `MITTIS`.
- Kun ajomääräyksessä on jo MITTIS, muiden pistevälien valinta kiertää vain `AIKA` ↔ `NOPEUS`. Olemassa olevan MITTIS-välin oma muokkaus säilyy mahdollisena.
- Oikea siirtyy arvoon.

### Vaihe B: arvo

| Tyyppi | Syöttö | Validointi | Ajonäyttö |
|---|---|---|---|
| `TIME` | minuutit ja sekunnit | 1–3599 s | `M:SS`, esimerkiksi `3:40` |
| `SPEED` | kaksinumeroinen kokonaisluku | 1–99 km/h | esimerkiksi `42` |
| `MITTIS` | ensin kokonaiset metrit, sitten saman välin aika | 1000–9999 m ja 1–3599 s | mittisrivillä matka ja `M:SS` |

- Kursori aloittaa vasemmanpuoleisesta muokattavasta numerosta.
- Ylös/alas muuttaa numeroa.
- Oikea siirtyy seuraavaan numeroon.
- Vasen palaa edelliseen numeroon tai määräystyyppiin.
- Pitkä ylös/alas käyttää yhtä parametroitavaa toistonopeutta. Päävalikon `KERROIN`-muokkauksessa jokainen pitkätoistoaskel muuttaa arvoa 10 yksikköä; lyhyt painallus muuttaa yhden.
- Nollamääräystä ei voi hyväksyä.

Syöttö voi käyttää kiinteitä numeropaikkoja, mutta katselu- ja ajonäkymä jättää minuutin etunollan pois.

### Vaihe C: seuraava valinta

Viimeisen numeron jälkeen ei kysytä erikseen `SEURAAVA` / `JAT` / `MAALI`.
Valitaan suoraan:

1. `AIKA` (oletus), joka päättää nykyisen välin normaalipisteeseen ja avaa
   seuraavan TIME-välin arvon
2. `NOPEUS`, joka päättää nykyisen välin normaalipisteeseen ja avaa seuraavan
   SPEED-välin arvon
3. `MITTIS`, joka päättää nykyisen välin normaalipisteeseen ja avaa seuraavan
   MITTIS-välin referenssimatkan ja ajan; valinta ohitetaan, jos mittis on jo
   syötetty
4. `MAALI`, kun ajomääräys päätetään
5. `JAT`, joka avaa kilpailutyypin mukaiset JAT-parametrit.

Valinta kiertää molempiin suuntiin. Oletuksesta `AIKA` alas tulee `NOPEUS` ja
ylös `JAT`; `JAT`-kohdasta ylöspäin tulee `MAALI`. `MITTIS` ohitetaan kierrossa,
kun ajomääräyksessä on jo mittis.

MITTIS säilyy määräystyyppinä ja vanhojen ajomääräysten datamalli säilyy
muuttumattomana.

## 11.4 Ajomääräyksen muokkaus

- Aina kun ajomääräys on olemassa, muokkaukseen siirrytään kohdan 11.2 `MUOKKAA AJOMÄÄRÄYS` -valinnalla. Kokonaan uuden ajomääräyksen tekemiseen käytetään oletuksena valittua `UUSI AJOMÄÄRÄYS` -toimintoa.
- Muokkaus avautuu näkymään `JAKSO [1]`. Ylös tästä valitsee kilpailutasoisen
  `LÄHTÖAIKA`-kohdan ja alas myöhemmät jaksot.
- Oikea avaa valitun jakson ensimmäisen pistevälin. Ylös/alas selaa vain tämän
  jakson pistevälejä.
- Yksittäinen aktiivinen tai tuleva pisteväli voidaan korjata.
- Hyväksytty muutos jää voimaan eteenpäin siirryttäessä.
- Pitkä vasen hylkää vain keskeneräisen pistevälimuutoksen kilpailun aikana.
- Jos keskeneräisessä ajomääräyksessä ei ole maalia, pitkä vasen kysyy keskeytyksen: vasen = ei, oikea = kyllä.
- Jakson viimeisessä pistevälissä alas palaa jakson valintaan samoin kuin vasen.
- `LÄHTÖAIKA` avaa koko kilpailun `HH:MM`-lähtöajan muokkauksen. Hyväksytty aika
  tallennetaan `RouteOrder`-rakenteeseen ja ajomääräys aktivoidaan uudelleen
  samalla tavoin kuin muu hyväksytty ajomääräysmuutos.
- MITTIS-rivi näyttää sekä referenssimatkan että saman välin syötetyn ajan, myös viimeisenä pistevälinä.
- Ensimmäinen pisteväli esitetään `L-1` ja maali päätepisteenä `M`, esimerkiksi `3-M`.
- Oikea avaa valitun pistevälin muokkaukseen.
- Vasen palaa selausnäkymästä tai peruuttaa keskeneräisen muokkauksen navigointimallin mukaisesti.

## 11.5 JAT-lähtöajan syöttö

- `EMIT_JAT_OFFSET` laskee ja hyväksyy tarkan tuloajan sekä ajomääräyksen
  lisäminuutit automaattisesti. Sillä ei avata muokkaus- tai vahvistusvaihetta.
- Muiden JAT-tyyppien lähtöaikanäkymässä näytetään yhtä aikaa ehdotettu
  lähtöaika ja nykyinen kello sekunnin tarkkuudella.
- Kursori on minuuteissa.
- Ylös/alas muuttaa aikaa yhden minuutin ja tunnit vaihtuvat ylivuodossa.
- Oikea hyväksyy muokattavien JAT-tyyppien ajan.
- Vasen hylkää muutoksen.
- Näytöllä MAY näkyä pienempänä nykyinen kellonaika, JAT-tuloaika ja lopullinen aikaero.
- Hyväksymisen jälkeen JAT-tuloaika poistuu näytöltä.
- JAT-valintojen käyttöliittymätekstit ovat `JAT+AIKA`, `JAT+MLA` ja `JAT+ULA`. Domainin `JatType`-tunnisteet säilyvät ennallaan.

## 11.6 Lisämääräys, lisäajo-ohje ja tiekatko

Vaihtopisteen pitkä painallus avaa `LISÄMÄÄRÄYS` / `TIEKATKO` -valinnan.
Kilpailussa saatu lisämääräys tai lisäajo-ohje syötetään samalla
`LISÄMÄÄRÄYS`-toiminnolla. Ylös/alas vaihtaa, oikea avaa ja vasen peruuttaa.
Varsinaiset säännöt ovat sivulla [Lisämääräys ja tiekatko](12_Tiekatko_TK).


## 11.7 Tripit ja ulkoinen tripnäyttö

Trip-valikon vähimmäissisältö:

1. `NÄYTÄ: TRIP 1 / TRIP 2 / TRIP 1+2`
2. `ULK.NOLLAUS: 1 / 2`
3. `SIS.NOLLAUS: 1 / 2`
4. `NOLLAA TRIP 1`
5. `NOLLAA TRIP 2`
6. `ULKOINEN TRIP: TRIP 1 / TRIP 2`, kun ulkoinen näyttö toteutetaan

- Pääkompun oma nollauspainike nollaa `SIS.NOLLAUS`-kohteen.
- Molemmat ulkoiset maadoittavat nollaustulot nollaavat saman
  `ULK.NOLLAUS`-kohteen.
- `NÄYTÄ` ei muuta nollauskohteita.
- Trip 2:n nollaus ei kuulu JAT-automaatioon.
- Ulkoisen näytön nollauspyyntö sisältää kanavan. Pääkompu nollaa vain pyynnössä nimetyn tripin.
- Ulkoisen näytön paikallista 1 m / 10 m tarkkuutta ei aseteta pääkompun valikosta.

## 11.8 Pisteet ja tapahtumat

- `JAKSOJEN PISTEET` selaa kaikki tallennetut `StageResult`-arvot järjestyksessä, myös maaliin päättyvän viimeisen jakson. Ylempi rivi on `JAKSO n  p` ja alempi saman kokoisena `YHTEENSÄ p`; sanaa `DELTA` ei näytetä.
- Erillistä `KOKONAISPISTEET`-valikkokohtaa ei käytetä, koska kokonaispisteet näkyvät jokaisen jaksotuloksen yhteydessä.
- `TAPAHTUMAT` selaa tapahtumia järjestyksessä ja ilmaisee perutun tapahtuman yksiselitteisesti.
- Ylös/alas selaa ja vasen palaa tulosvalikkoon. Erillistä `TAKAISIN`-valintaa ei lisätä.

## 11.9 Pulssidiagnostiikka

`JÄRJESTELMÄ -> DIAGNOSTIIKKA -> oikea` avaa pulssidiagnostiikan. Näkyvissä
ovat kerroin, minimipulssiväli, havaitut, hyväksytyt, hylätyt ja corelle
välitetyt reunat, viimeiset välit, ikä, minimi/maksimi, taajuus, nopeus,
ylivuodot ja 32 näytteen historian tila.

- Alas nollaa vain diagnostiikan seurantajakson.
- Oikea jäädyttää historian ja käynnistää ei-estävän USB-raportin.
- Vasen palaa yleisdiagnostiikkaan.
- USB-komennot ovat `p` (raportti) ja `r` (diagnostiikan nollaus).

Diagnostiikan nollaus ei muuta suodatinta, kalibrointia, trippien arvoja,
kilpailumatkoja tai kilpailun tilaa. Ensimmäinen vähintään 1,8-kertainen
hyväksytty pulssiväli jäädyttää historian tutkittavaksi; tämä on vihje, ei
yksinään todiste puuttuneesta fyysisestä pulssista.
