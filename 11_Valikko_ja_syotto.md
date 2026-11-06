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
7. painike- ja muut järjestelmäasetukset.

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

### Vaihe C: jatkotoiminto

Viimeisen numeron jälkeen valitaan:

1. `SEURAAVA` (oletus)
2. `JAT`
3. `MAALI`, kun ajomääräys päätetään.

Oikea hyväksyy valinnan. `JAT` avaa [kilpailutyypin](6_Kilpailutyyppi_EMIT_ja_ei_EMIT) mukaiset parametrit. MITTIS on määräystyyppi eikä jatkotoiminto. Se sisältää yhden pistevälin 1000–9999 metrin referenssimatkan ja TIME-muotoisen ajoajan; MITTIS-ajaksi ei voi valita SPEED-määräystä.

## 11.4 Ajomääräyksen muokkaus

- Aina kun ajomääräys on olemassa, muokkaukseen siirrytään kohdan 11.2 `MUOKKAA AJOMÄÄRÄYS` -valinnalla. Kokonaan uuden ajomääräyksen tekemiseen käytetään oletuksena valittua `UUSI AJOMÄÄRÄYS` -toimintoa.
- Ennen kilpailua muokkaus alkaa ensimmäisestä pistevälistä.
- Kilpailun aikana muokkaus alkaa aktiivisesta pistevälistä.
- Yksittäinen aktiivinen tai tuleva pisteväli voidaan korjata.
- Hyväksytty muutos jää voimaan eteenpäin siirryttäessä.
- Pitkä vasen hylkää vain keskeneräisen pistevälimuutoksen kilpailun aikana.
- Jos keskeneräisessä ajomääräyksessä ei ole maalia, pitkä vasen kysyy keskeytyksen: vasen = ei, oikea = kyllä.
- Ajomääräyksen selaus alkaa kilpailun lähtöajasta muodossa `LÄHTÖ HH:MM`. Sen jälkeen pistevälit selataan ylös/alas. Kilpailun aikana näkymä MAY avautua aktiiviseen pisteväliin.
- MITTIS-rivi näyttää sekä referenssimatkan että saman välin syötetyn ajan, myös viimeisenä pistevälinä.
- Ensimmäinen pisteväli esitetään `L-1` ja maali päätepisteenä `M`, esimerkiksi `3-M`.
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
- JAT-valintojen käyttöliittymätekstit ovat `JAT+AIKA`, `JAT+MLA` ja `JAT+ULA`. Domainin `JatType`-tunnisteet säilyvät ennallaan.

## 11.6 Lisämääräys ja tiekatko

Vaihtopisteen pitkä painallus avaa `LISÄMÄÄRÄYS` / `TIEKATKO` -valinnan. Ylös/alas vaihtaa, oikea avaa ja vasen peruuttaa. Varsinaiset säännöt ovat sivulla [Lisämääräys ja tiekatko](12_Tiekatko_TK).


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

## 11.9 Painikeasetukset ja näytön sammutus

Nykyisen valikkorakenteen polku on `JÄRJESTELMÄ → PAINIKEASETUKSET`.

- `VIRTAPAINIKE: POIS / PÄÄLLE`: oikea vaihtaa toimintoa. Oletus jokaisessa
  käynnistyksessä on pois; asetusta ei tallenneta NVS:ään.
- `SAMMUTA NÄYTTÖ`: oikea sammuttaa näytön virtapainikeasetuksesta riippumatta.
- Mikä tahansa vakaa näppäinpainallus tai ulkoinen nollaus herättää näytön.
  Normaali painiketoiminto säilyy, myös ulkoisen nollauksen kohde ja pito.
- Näytön sammutus ei pysäytä kelloa, trippien kertymistä tai kilpailua.

## 11.10 Pulssidiagnostiikka

`JÄRJESTELMÄ → DIAGNOSTIIKKA → oikea` avaa pulssisivun. Näkyvissä ovat kerroin,
minimipulssiväli, havaitut/hyväksytyt/hylätyt/välitetyt, viimeiset erilliset
havaittu- ja hyväksytty-välit, ikä, min/max, taajuus, nopeus ja ylivuodot.
Alas nollaa vain seurantajakson; oikea jäädyttää historian ja tulostaa sen
USB-sarjaporttiin. Vasen palaa yleisdiagnostiikkaan. USB-komennot ovat
`p` (tilannekuva ja historia) sekä `r` (vain diagnostiikan nollaus).

32 näytteen rengaspuskuri säilyttää viimeiset reunat. Vähintään 1,8-kertainen
hyväksytty pulssiväli jäädyttää ensimmäisen poikkeaman ympäristön, myös sitä
edeltävät reunat. Todellinen hidastuminen voi tuottaa saman vihjeen: kyse ei
ole puuttuvan pulssin todisteesta. Uusi jakso aloitetaan nollauksella.
Jäädytyksen jälkeen tallentamatta jätetyt näytteet ja rullaavan historian
ylikirjoitukset raportoidaan erikseen. Pulssilaskurit jatkavat aina.

Havaitut reunat tarkoittavat ISR:n näkemiä reunoja. Ne eivät mittaa nastalle
saapumattomia tai ISR:ltä puuttuneita fyysisiä pulsseja. Hyväksyttyjen ja
välitettyjen ero sisältää pääsilmukkaan odottavat pulssit; pysäytetyn ja
tyhjennetyn jakson lopussa lukujen pitää täsmätä ilman ylivuotoa.
Nollausrajalla odottava pulssierä toimitetaan normaaliin matkalaskentaan,
mutta kuuluu diagnostiikassa päättyvään jaksoon. Suodatinta, kalibrointia,
trippejä tai kilpailumatkoja ei nollata. Aikaleimat ja pulssivälit ovat
uint32-mikrosekunteja; erotus käsittelee kiertymisen modulo 2^32 (noin 71,6 min).
Sitä pidempi yksittäinen väli/ikä ei ole tästä aikaleimasta yksikäsitteinen.
