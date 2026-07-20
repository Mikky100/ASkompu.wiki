# 3. Laitteisto ja painikkeet

## Prototyyppialustat

| Portti | Näyttö | Rooli |
|---|---|---|
| `JC4827W543N` | 4,3 tuumaa, 480×272, ESP32-S3 | Ensisijainen integroitu prototyyppi |
| `ESP32S3_SPI480x320` | erillinen ESP32-S3 ja 4,0 tuuman 480×320 SPI-TFT | Ensisijainen modulaarinen prototyyppi |
| `LILYGO_TDISPLAY_S3` | 1,9 tuumaa, 320×170 vaakasuunnassa | Logiikan ja supistetun layoutin prototyyppi sekä ulkoisen tripnäytön ensisijainen referenssilaite |

Core-logiikka ei saa riippua näytön resoluutiosta tai ohjainpiiristä. Näyttöportti toteuttaa [DisplayModelin](Codex_04_ViewModel_ja_UI) valitulle laitteelle.

## ESP32S3_SPI480x320-kortin pinout

Erillisen 4,0 tuuman SPI-näytön prototyypissä käytettävä N16R8-kortti on 44-nastainen `YD-ESP32-S3`, jonka nastajärjestys vastaa `ESP32-S3-DevKitC-1`-korttia.

![YD-ESP32-S3 / ESP32-S3-DevKitC-1 clone pinout](images/YD-ESP32-S3-DevKitC-1-clone-pinout.jpg)

Kuvan lähde: [rtek1000/YD-ESP32-23](https://github.com/rtek1000/YD-ESP32-23/blob/main/yd-esp32-s3-devkitc-1-clone-pinout.jpg), alkuperäinen pinout-grafiikka VCC-GND Studio / Renzo Mischianti, `CC BY-NC-ND`.

N16R8-version Octal-PSRAM käyttää GPIO-nastoja 35–37, joten niitä ei saa käyttää ASkompun ulkoisiin liitäntöihin. Kuvan vaihtoehtoisia toimintonimiä ei pidä tulkita ASkompun johdotukseksi; portin varsinainen GPIO-kartta määritetään korttikohtaisessa konfiguraatiossa.

### Vahvistettu ESP32-S3 N16R8 + ILI9488 -prototyyppi

PlatformIO-profiili `esp32s3-ili9488-main` käyttää 16 Mt QD-flashia, 8 Mt OPI-PSRAMia ja 480×320-vaakanäkymää. Näyttö on kytketty seuraavasti:

| ILI9488-signaali | GPIO / syöttö |
|---|---:|
| LED | GPIO9, aktiivinen HIGH |
| SCK | GPIO10 |
| MOSI/SDI | GPIO11 |
| DC/RS | GPIO12 |
| RESET | GPIO13 |
| CS | GPIO14 |
| VCC | ulkoinen 5 V |
| GND | kortin kanssa yhteinen GND |
| SDO/MISO | ei kytketä |

Toiminnalliset tulot ovat:

| Toiminto | GPIO |
|---|---:|
| Vasen / ylös / alas / oikea | 4 / 5 / 6 / 7 |
| Vaihtopiste / AT | 15 / 16 |
| Trip 1 / Trip 2 -nollaus | 17 / 18 |
| Matkapulssi / peruutus | 19 / 20 |
| Jalkanollaus | 21 |
| Ulkoisen tripin TX / RX | 47 / 48, varattu |

GPIO19 ja GPIO20 korvaavat tämän profiilin native-USB D−/D+ -toiminnot, joten native USB, USB CDC, MSC ja DFU ovat pois käytöstä. Nykyisessä fyysisessä prototyypissä ohjelmointi onnistuu BOOT-painike pohjassa vasemman USB-liitännän kautta. Ohjelmoinnin jälkeen USB irrotetaan ja kortti sekä näyttö syötetään samasta ulkoisesta 5 V- ja GND-lähteestä, koska ohjelmointikytkentä ei ole antanut näytölle luotettavaa 5 V syöttöä. GPIO9 on vain aktiivisen HIGH-taustavalosignaalin ohjaus.

ILI9488 käyttää 40 MHz SPI-kelloa ja näyttöinversiota värien oikeaa toistoa varten. Perus- ja kilpailunäkymän normaali enimmäispäivitysväli on 50 ms; LilyGO-profiilissa se on 100 ms. Koko 480×320-ruutua ei siirretä jokaisella päivityksellä, vaan portti siirtää muuttuneet sprite-alueet. Trip 1, kello, nykyinen pisteväli, aikaero, seuraava pisteväli ja debug-rivi voidaan päivittää erillisinä alueina.

## Vahvistettu LilyGO-testiprototyyppi

Ensimmäisen laitedemon testialusta on tavallinen 1,9 tuuman `LILYGO_TDISPLAY_S3`, jonka näyttö on 320×170 pikseliä vaakasuunnassa. Seuraava johdotus on fyysisestä testilaudasta vahvistettu prototyyppikartta:

| Toiminto | LilyGO GPIO | Johdon väri | Kytkentä |
|---|---:|---|---|
| Vasen | 1 | harmaa | ulkoinen painike GPIO:n ja painikkeiden yhteisen GND:n välillä |
| Ylös | 2 | punainen | ulkoinen painike GPIO:n ja painikkeiden yhteisen GND:n välillä |
| Alas | 3 | oranssi | ulkoinen painike GPIO:n ja painikkeiden yhteisen GND:n välillä |
| Oikea | 10 | keltainen | ulkoinen painike GPIO:n ja painikkeiden yhteisen GND:n välillä |
| Trip 2 -nollaus | 11 | porttikohtainen | ulkoinen painike GPIO:n ja yhteisen GND:n välillä |
| AT | 12 | porttikohtainen | ulkoinen painike GPIO:n ja yhteisen GND:n välillä |
| Peruutussignaali | 13 | porttikohtainen | jatkuva aktiivinen LOW -tasotulo |
| Vaihtopiste | 14 | piirilevyn sisäinen | LilyGOn oma painike, aktiivinen LOW |
| Painikkeiden GND | GND | sininen | ulkoisten painikkeiden yhteinen maa |
| Nopeus- ja matkapulssi | 16 | musta | ESP32-C3:n GPIO2 |
| Pulssigeneraattorin GND | GND | valkoinen | ESP32-C3:n GND |

Kaikki painikkeet luetaan aktiivisena LOW-tasona sisäisellä pull-up-vastuksella. GPIO13 on jatkuva tasotulo: LOW tarkoittaa peruutusta ja HIGH ajoa eteenpäin. LilyGO-testiprofiili hyväksyy uuden suunnan, kun taso on pysynyt samana 20 ms; vakaa suunta luetaan ennen pulssierän käsittelyä. ESP32-C3-pulssigeneraattorin lähtö on 3,3 V logiikkaa. LilyGOlla ja ESP32-C3:lla MUST olla yhteinen GND. Jos molemmat kortit saavat virran omista USB-liitännöistään, niiden 5 V -pinnejä MUST NOT yhdistää.

Painiketulkinta käyttää 20 ms jatkuvaa debouncea ja hylkää saman fyysisen painalluksen jälkeen 150 ms sisällä syntyvän toisen vakaan painallussyklin. Oikean painikkeen suoja-aika on 350 ms ja sen normaali navigointitapahtuma syntyy vasta vakaan vapautuksen jälkeen. Suoja koskee myös vapautuksesta muodostettavaa lyhyttä vaihtopistepainallusta; pitkä painallus ja ylös/alas-toisto säilyvät erillisinä tapahtumina.

Trip 1 -nollaus ja jalkanollaus säilyvät core-toimintoina, mutta niillä ei ole fyysistä GPIO-syötettä tässä LilyGO-testiprofiilissa. GPIO14 MUST NOT muodostaa Trip 1 -nollausta.

Tämä kartta on ensimmäisen demon ja nykyisen testilaudan porttikohtainen totuus. Se ei muuta core-rajapintaa eikä lukitse lopullisen kilpailulaitteen GPIO-valintoja.

## Pakolliset fyysiset syötteet lopullisessa laitteessa

| Toiminto | Alustava GPIO | Käyttäytyminen |
|---|---:|---|
| Vasen | porttikohtainen | takaisin/peruuta; pitkä painallus keskeyttää nykyisen toiminnon |
| Ylös | porttikohtainen | edellinen tai arvon kasvatus |
| Alas | porttikohtainen | seuraava tai arvon pienennys |
| Oikea | porttikohtainen | avaa, jatkaa tai hyväksyy |
| Vaihtopiste | porttikohtainen | lyhyt vapautus tekee vaihtopisteen; pitkä painallus avaa lisämääräys/TK-valinnan |
| AT | porttikohtainen | vapautus tallentaa AT-tapahtuman |
| Peruutussignaali | porttikohtainen | aktiivisena matkapulssi vähentää matkaa |
| Trip 1 -nollaus | porttikohtainen | nollaa Trip 1:n ilman vahvistusta |
| Trip 2 -nollaus | porttikohtainen | nollaa vain Trip 2:n ilman vahvistusta |
| Matkapulssi | porttikohtainen | nopeus- ja matkapulssi |
| Jalkanollaus | porttikohtainen | rinnakkainen Trip 1 -nollaus |

Erillistä TK-nappia ei tässä määrittelyssä ole. TK avataan vaihtopistenapin pitkällä painalluksella.

## Painikkeiden fyysinen toteutus

- Painikkeiden MUST antaa sormessa tuntuva mekaaninen naksahdus.
- Nuoliryhmä sijoitetaan näytön oikean alakulman alapuolelle.
- Vaihtopiste-, AT-, Trip 1- ja Trip 2 -nollauspainikkeet sijoitetaan erilleen toisistaan ja nuoliryhmästä.
- Trip 1- ja Trip 2 -painikkeiden muodon tai sijainnin MUST erottaa ne toisistaan.
- Kriittisten painikkeiden muodon tai sijainnin SHOULD erottua niin, että niitä voi käyttää katsomatta.
- Kosketusnäyttö MAY olla prototyypissä, mutta kilpailutoiminto ei saa edellyttää sitä.

## Nappitapahtumat

- Debounce-oletus on `20 ms`.
- Aktiivisen LOW-painikkeen molemmat reunat aikaleimataan `CHANGE`-keskeytyksessä pieneen painikekohtaiseen rengaspuskuriin. Debounce sekä lyhyen, pitkän ja toistuvan painalluksen tulkinta tehdään keskeytyksen ulkopuolella.
- Reunapuskuri säilyttää myös kokonaan näyttösiirron aikana tapahtuneen lyhyen painalluksen.
- Vaihtopisteen pitkän painalluksen oletusraja on `1200 ms`.
- Lyhyt vaihtopistetapahtuma syntyy vapautuksessa. Pitkä painallus ei saa muodostaa vaihtopistettä.
- Ylös/alas: lyhyt painallus tekee yhden askeleen. Pitkä painallus tekee heti yhden askeleen ja aloittaa `longPressDelayMs`-viiveen jälkeen toiston nopeudella `repeatRateHz`.
- Toistolla on vain yksi nopeustaso.
- Trip 1- ja Trip 2 -nollaus toimivat kaikissa käyttötiloissa ilman vahvistusta.

Alustavat GPIO:t ovat porttikohtaisia oletuksia, eivät core-rajapinnan pysyviä arvoja.


## Ulkoinen tripnäyttö

- `LILYGO_TDISPLAY_S3` on ulkoisen tripnäytön ensisijainen referenssitoteutus. Sen soveltuvuus lopulliseen käyttöön vahvistetaan näyttö-, kirkkaus-, lämpötila-, käynnistys-, virransyöttö- ja autotesteillä.
- LilyGOn piirilevyn omat painikkeet ovat vain testi-, debug- ja huoltokäyttöön. Niitä MUST NOT käyttää auton koeajossa kilpailutoimintojen ohjaamiseen.
- Autotestissä ja lopullisessa toteutuksessa ulkoisella näytöllä on erillinen koteloon asennettu, mekaanisesti tuntuva trip-nollauspainike.
- Ulkoinen näyttö lähettää nollauspyynnön pääkompulle eikä muuta triparvoa itsenäisesti. Pääkompu kuittaa hyväksytyn pyynnön seuraavassa tilapäivityksessä.
- Ulkoisen näytön lähde on `TRIP_1` tai `TRIP_2`; oletus on `TRIP_1`. Ulkoinen nollauspainike kohdistuu aina määritettyyn lähteeseen.
- Alustava yhteys on kaksisuuntainen 3,3 V UART noin 0,5 m CAT6-kaapelilla. Samassa kaapelissa kulkevat 5 V ja GND.
- RJ45/8P8C-liitäntä ei ole Ethernet eikä PoE, ja se MUST merkitä selvästi `AS-TRIP – EI ETHERNET / NOT LAN / NOT PoE`.
- Alustava pinnitys on: 1 = pääkompu TX, 2 = GND, 3 = ulkoinen TX, 6 = GND, 4–5 = +5 V ja 7–8 = GND.
- RS-485 ei ole ensimmäisen version vaatimus. Virtakesto, häiriönsieto ja mahdollinen myöhempi RS-485 päätetään mittausten perusteella.
- Ulkoisen tripnäytön protokolla ja toiminnallisuus eivät saa riippua LilyGOn näyttöajurista tai piirilevypainikkeista.
