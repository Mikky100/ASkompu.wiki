# 4. Näyttö ja käyttöliittymä

Tämä sivu on kaikkien näyttöformaattien, ajonäkymien ja näyttöparametrien ensisijainen määrittely.

## 4.1 Periaatteet

- Ajonäytön arvot ovat suuria, oikeista reunoista tai merkkipaikoista vakaita ja ilman yksiköitä.
- Normaalitilassa ei näytetä otsikoita `TRIP`, `AIKAERO`, `KELLO` tai `PISTEVÄLIT`.
- `showWidgetLabels=true` näyttää käytössä olevat tunnisteet ilman yksiköitä. Selitteet eivät saa muuttaa numeroiden paikkaa tai kokoa. Nykyisessä perusnäkymässä selite on Trip 1:n kanavatunnus `1`.
- Arvot käyttävät tasalevyisiä numeroita.
- Näyttö ei käytä jatkuvia animaatioita. Wikin erikseen määräämä vilkutus on poikkeus.
- Aikaeron, tripin, kellon sekä nykyisen ja seuraavan pistevälin paikat pysyvät profiilin sisällä samoina.

## 4.2 Ajonäytön widgetit

| Widget | Kooditunniste | Formaatti | Tasaus |
|---|---|---|---|
| Trip | `TRIP` | `1.234`, `1.230` tai `12.34` | kiinteät merkkipaikat |
| Aikaero | `TIME_DELTA` | `0`, `+7`, `−42`, `+1234`, `−1234` tai `+1:15` | oikealle |
| Kello | `CLOCK` | `HH:MM:SS` | profiilin mukaan |
| Pistevälit | `SEGMENTS` | nykyinen `5-6 42`, seuraava `6-7 3:40` | sisäisesti kiinteä |

### Aikaero

- Sekuntimuodossa ei käytetä etunollia.
- Kenttään MUST mahtua etumerkki ja neljä numeroa.
- Kenttä tasataan oikealle; oikea reuna ei liiku arvon pituuden muuttuessa.
- Nolla näytetään `0`.
- Asetus `timeDeltaFormat` valitsee `SECONDS` tai `MINUTES_SECONDS`.
- Minuutti–sekuntimuodossa minuutin etunollaa ei näytetä: `+1:15`, ei `+01:15`. Minuutit saavat ylittää 60.

### Pistevälit

Nykyinen pisteväli näytetään kilpailualueen vasemmassa laidassa, aikaero keskellä ja seuraava pisteväli oikeassa laidassa.

```text
5-6       +7       6-7
 42                3:40
```

- Aikaero on alueen suurin ja ensisijainen arvo.
- Nykyisen ja seuraavan pistevälin tunnisteet ovat noin 30 % aiempaa pienempiä ja niiden aika- tai nopeusarvot noin 20–25 % pienempiä kuin ensimmäisessä 480×320-layoutissa.
- Pistevälin tunniste on sen aika- tai nopeusarvon yläpuolella.
- Näytetään vain pistevälille asetettu suure: `SPEED` ilman desimaaleja tai `TIME` muodossa `M:SS`.
- Tyyppiä, yksikköä tai selitettä ei näytetä. Kaksoispiste erottaa ajan nopeudesta.
- Nykyinen rivi MAY saada sijaintiin tai muotoon perustuvan korostuksen, esimerkiksi vasemman reunaviivan.
- Lähtöpiste eli piste nolla näytetään kirjaimella `L`. Maaliin päättyvän viimeisen pistevälin päätepiste näytetään kirjaimella `M`, esimerkiksi `L-1` ja `8-M`.
- Pistevälin tunnisteen yläpuolella näytetään päätepisteen mukaan `JAT` tai `MAALI`. Tavalliselle MITTIS-pistevälille näytetään `MITTIS`. Jos MITTIS päättyy JAT:iin tai maaliin, päätepisteen selite `JAT` tai `MAALI` on ensisijainen.

## 4.3 Tripin näyttötarkkuus

Valikossa on kolme vaihtoehtoa:

| Asetus | Koodiarvo | Käyttäytyminen |
|---|---|---|
| 1 m | `METER` | `1.234` |
| 10 m | `TEN_METER` | `1.230`; viimeinen numero on kiinteä nolla |
| Automaatti | `AUTO` | tarkkuus valitaan suodatetun nopeuden perusteella |

Automaattitilan oletus:

- nopeus yli `31 km/h` vähintään `tripAutoDwellMs` ajan → `TEN_METER`
- nopeus alle `29 km/h` vähintään `tripAutoDwellMs` ajan → `METER`
- välillä 29–31 km/h säilytetään nykyinen tila
- `tripAutoDwellMs` oletus on `1500 ms`.

Sisäinen trip säilyy aina täydellä tarkkuudella. Kymmenen metrin näyttö katkaisee arvon alaspäin; se ei pyöristä. Esimerkiksi sisäinen `1.238 km` näytetään `1.230`.

Nelinumeroisessa tripissä metritarkkuus päättyy arvoon `9.999`. Kun matka on vähintään 10 km, näyttö käyttää vähintään 10 metrin muotoa, esimerkiksi `12.34`, nopeudesta riippumatta.

## 4.4 Trip 2 ja ulkoinen tripnäyttö

- Trip 2 MUST olla tarkasteltavissa vähintään yhdessä pääkompun näkymässä ilman kilpailutilan muuttamista.
- Nykyisessä perusnäkymässä Trip 2 on piilotettu. Sen laskenta, erillinen nollaus, valikkotoiminto ja diagnostiikkatieto säilyvät.
- Kun `showWidgetLabels=false`, Trip 1:n kanavatunnusta ei piirretä. Kun asetus on päällä, nykyinen perusnäkymä näyttää arvon vieressä tunnisteen `1`.
- Trip 2:n näyttäminen ei saa syrjäyttää ajonäkymän kriittisiä tietoja. Samanaikainen näyttäminen pääajonäkymässä ei ole ensimmäisen vaiheen vaatimus.
- Pääkompun Trip 1- ja Trip 2 -näkymät käyttävät pääkompun omaa `TripDisplayMode`-asetusta.
- Ulkoisen näytön tarkkuus `ONE_METER` tai `TEN_METERS` on ulkoisen laitteen paikallinen asetus. Se MUST NOT seurata tai muuttaa pääkompun triptarkkuutta.
- Ulkoisessa näytössä lähde `TRIP_1` tai `TRIP_2` sekä tarkkuus MUST ilmaista yksiselitteisesti.
- Yhteyden vanhentuminen MUST näkyä erillisenä tilana; viimeistä arvoa ei saa esittää uutena mittauksena.

## 4.5 Layout-profiilit

Jokaisella widgetillä on porttikohtaiset prosenttiarvot `(x, y, w, h)` sekä `fontScale`. Profiilit ovat nimettyjä ja validoituja; käyttäjä ei rakenna vapaasti päällekkäisiä alueita.

Ensimmäiset profiilit:

1. `INTERNAL_TRIP`: trip ja aikaero ovat tärkeimmät arvot; kello ja pistevälit käyttävät kaksi muuta aluetta.
2. `EXTERNAL_TRIP`: sisäinen trip-widget piilotetaan, aikaeroa tai kelloa voidaan kasvattaa ja pistevälit pysyvät omassa alueessaan.
3. `TIME_DELTA_FOCUS` MAY lisätä aikaeron fonttiskaalaa muun geometrian pysyessä vakaana.

Ensimmäisessä toteutuksessa MUST olla `INTERNAL_TRIP`. `EXTERNAL_TRIP` toteutetaan ulkoisen näytön yhteydessä.

## 4.6 JAT-tulos

JAT-vaihtopisteen painallushetkellä:

1. käynnissä oleva aikaero jäädytetään näkyvään arvoonsa
2. kellonaika jäädytetään täsmälleen vaihtopistepainalluksen tuloajaksi
3. pysäytetty kellonaika näytetään normaalikelloa vahvemmalla leikkauksella
4. tuloaika ja lopullinen aikaero tallennetaan JAT-tapahtumaan
5. ihanneaikaa ei näytetä erillisenä arvona.

JAT-tuloksen oletuskesto on `5 s`; `jatResultSeconds` on säädettävissä välillä 0–20 s. Oikea ohittaa tulosvaiheen. JAT-tulos on tilanäkymä ja saa ohittaa käyttäjän normaalin profiilin, jotta tuloaika näkyy aina.

## 4.6 AT ja maali

- AT näyttää painallushetken `HH:MM:SS` aikaeron paikalla. AT ei jäädytä muuta ajonäyttöä tai laskentaa.
- AT-näyttö päättyy sivun [Tilat ja jakson kulku](5_Tilat_ja_jakson_kulku) mukaisella näyttömatkalla.
- Maalissa aikaero ja vaihtopistepainalluksen kellonaika jäädytetään kuten JAT:ssa. Maalituloksessa näytetään selkeästi `MAALI`, jäädytetty kellonaika muodossa `HH:MM:SS` ja kokonaispisteet muodossa `YHTEENSÄ n`.
- Maalituloksesta vasen tai oikea palaa kilpailun päättävään normaaliin perusnäkymään. Jakso- ja kokonaispisteet sekä tapahtumat säilyvät tulosvalikossa.
- `WAIT_START`-tilan ajonäkymässä ei näytetä erillistä `ODOTA LÄHTÖÄ`- tai `ODOTA LÄHTÖAIKAA` -tekstiä; lähtöä edeltävä aikaero ja muu ajonäyttö riittävät ilmaisemaan tilan.
- `WAIT_START`-tilassa alkava pisteväli näytetään oikeanpuoleisessa seuraavan pistevälin kentässä. JAT:n jälkeisessä odotuksessa kuljettaja näkee näin heti uuden jakson ensimmäisen pistevälin.

## 4.7 Valikko- ja muokkausnäkymät

- Erillistä Menu-, OK- tai Takaisin-painiketta ei ole.
- Ylös/alas avaavat valikon ajonäytöstä, oikea avaa tai hyväksyy ja vasen palaa tai hylkää.
- Valikossa näytetään kolme suurta riviä kerrallaan. Valittu rivi osoitetaan vasemman reunan korostuspalkilla.
- Muokkausnäkymä saa käyttää koko näyttöä.
- Kellonajan aktiivinen tunti- tai minuuttikenttä näytetään samanvärisissä hakasuluissa, esimerkiksi `[12]:30` tai `12:[30]`.
- Ajomääräyksen syöttö käyttää 480×320-näytöllä suurennettua otsikkoa, arvoa ja alaohjetta.
- Kun näyttöselitteet ovat päällä, näkymien toimintaohje piirretään aivan alareunaan samalla profiilikohtaisella ohjefontilla. Vasemman painikkeen ohje on vasemmalla, ylös/alas-ohje keskellä ja oikean painikkeen ohje oikealla. Ohje sisältää aina myös toiminnon eikä pelkkää painikkeen suuntaa. Vaiheen vaihtuessa myös otsikkoalue päivitetään; ajan syöttövaiheen otsikko ei saa jäädä edellisen valinnan otsikoksi.
- Kun näyttöselitteet ovat pois, sekä tunnisteet että alareunan painikeohjeet jätetään piirtämättä. Asetuksen muutos pakottaa koko näkymän päivityksen, jotta vanhoja selitteitä ei jää ruudulle.
- Kontekstiohjeet piirretään käyttäjän valitsemalla normaalilla tekstivärillä näytön alareunaan varattuun noin 10 % alueeseen. Käyttäjän valitsemaa tekstiväriä käytetään yhtenäisesti myös otsikoihin, valikkikorostuksiin, tuloksiin ja virheilmoituksiin.

### Jaksojen pisteet

- Jakson rivi näytetään muodossa `JAKSO n  p`, jossa `p` on kyseisen jakson pistemäärä. Rivillä ei käytetä sanaa `DELTA`.
- Alempi kokonaisrivi näytetään muodossa `YHTEENSÄ p`.
- Jakson pistemäärä ja kokonaispistemäärä piirretään samalla tekstikoolla.

## 4.8 Näytön päivitys

- Käyttöliittymätapahtuma pyytää välitöntä päivitystä eikä odota määräaikaispäivitystä.
- Staattista näkymää ei siirretä SPI-väylälle uudelleen ilman sisältömuutosta.
- Perusnäkymän kello, trip ja kilpailualue voidaan siirtää erillisinä rajattuina alueina.
- Kun valikon sisältö ja vieritysikkuna eivät muutu, ylös/alas siirtää vain kapean valintapalkin alueen.
- Koko ruutu siirretään näkymän, tekstivärin, kirkkauden tai seliteasetuksen muuttuessa.
- ILI9488-profiilin perus- ja kilpailunäkymän enimmäispäivitysväli on 50 ms. Kilpailualueen nykyinen pisteväli, aikaero, seuraava pisteväli ja debug-rivi päivitetään toisistaan riippumattomina alueina.

## 4.9 Parametrit

| Parametri | Oletus | Sallitut arvot |
|---|---:|---|
| `displayProfile` | `INTERNAL_TRIP` | portin tukemat profiilit |
| `textColor` | `WHITE` | `WHITE`, `RED`, `GREEN` |
| `showWidgetLabels` | `false` | `false`, `true` |
| `backlightPercent` | 100 | 10–100 %, 10 prosenttiyksikön askelin |
| `timeDeltaFormat` | `SECONDS` | `SECONDS`, `MINUTES_SECONDS` |
| `tripDisplayMode` | `METER` | `METER`, `TEN_METER`, `AUTO` |
| `tripAutoHighKmh` | 31 | kokonaisluku km/h |
| `tripAutoLowKmh` | 29 | kokonaisluku km/h; pienempi kuin yläraja |
| `tripAutoDwellMs` | 1500 | portin validoima alue |
| `jatResultSeconds` | 5 | 0–20 s |
| `atDisplayDistanceM` | 10 | 1–20 m |
