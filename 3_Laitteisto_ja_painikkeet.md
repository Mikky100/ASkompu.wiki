# 3. Laitteisto ja painikkeet

## Prototyyppialustat

| Portti | Näyttö | Rooli |
|---|---|---|
| `JC4827W543N` | 4,3 tuumaa, 480×272, ESP32-S3 | Ensisijainen integroitu prototyyppi |
| `ESP32S3_SPI480x320` | erillinen ESP32-S3 ja 4,0 tuuman 480×320 SPI-TFT | Ensisijainen modulaarinen prototyyppi |
| `LILYGO_TDISPLAY_S3` | 1,9 tuumaa, 320×170 vaakasuunnassa | Logiikan ja supistetun layoutin prototyyppi sekä ulkoisen tripnäytön ensisijainen referenssilaite |

Core-logiikka ei saa riippua näytön resoluutiosta tai ohjainpiiristä. Näyttöportti toteuttaa [DisplayModelin](Codex_04_ViewModel_ja_UI) valitulle laitteelle.

## Vahvistettu LilyGO-testiprototyyppi

Ensimmäisen laitedemon testialusta on tavallinen 1,9 tuuman `LILYGO_TDISPLAY_S3`, jonka näyttö on 320×170 pikseliä vaakasuunnassa. Seuraava johdotus on fyysisestä testilaudasta vahvistettu prototyyppikartta:

| Toiminto | LilyGO GPIO | Johdon väri | Kytkentä |
|---|---:|---|---|
| Vasen | 1 | harmaa | ulkoinen painike GPIO:n ja painikkeiden yhteisen GND:n välillä |
| Ylös | 2 | punainen | ulkoinen painike GPIO:n ja painikkeiden yhteisen GND:n välillä |
| Alas | 3 | oranssi | ulkoinen painike GPIO:n ja painikkeiden yhteisen GND:n välillä |
| Oikea | 10 | keltainen | ulkoinen painike GPIO:n ja painikkeiden yhteisen GND:n välillä |
| Painikkeiden GND | GND | sininen | kaikkien neljän ulkoisen nuolipainikkeen yhteinen maa |
| Trip 1 -nollaus | 14 | piirilevyn sisäinen | LilyGOn oma painike, aktiivinen LOW |
| Nopeus- ja matkapulssi | 16 | musta | ESP32-C3:n GPIO2 |
| Pulssigeneraattorin GND | GND | valkoinen | ESP32-C3:n GND |

Ulkoiset nuolipainikkeet ja Trip 1 -nollaus luetaan aktiivisena LOW-tasona sisäisellä pull-up-vastuksella. ESP32-C3-pulssigeneraattorin lähtö on 3,3 V logiikkaa. LilyGOlla ja ESP32-C3:lla MUST olla yhteinen GND. Jos molemmat kortit saavat virran omista USB-liitännöistään, niiden 5 V -pinnejä MUST NOT yhdistää.

Tämä kartta on ensimmäisen demon ja nykyisen testilaudan porttikohtainen totuus. Se ei muuta core-rajapintaa eikä lukitse lopullisen kilpailulaitteen GPIO-valintoja.

## Pakolliset fyysiset syötteet

| Toiminto | Alustava GPIO | Käyttäytyminen |
|---|---:|---|
| Vasen | 1 | takaisin/peruuta; pitkä painallus keskeyttää nykyisen toiminnon |
| Ylös | 2 | edellinen tai arvon kasvatus |
| Alas | 3 | seuraava tai arvon pienennys |
| Oikea | 10 | avaa, jatkaa tai hyväksyy |
| Vaihtopiste | 11 | lyhyt vapautus tekee vaihtopisteen; pitkä painallus avaa lisämääräys/TK-valinnan |
| AT | 12 | vapautus tallentaa AT-tapahtuman |
| Peruutussignaali | 13 | aktiivisena matkapulssi vähentää matkaa |
| Trip 1 -nollaus | 14 | nollaa Trip 1:n ilman vahvistusta |
| Trip 2 -nollaus | porttikohtainen | nollaa vain Trip 2:n ilman vahvistusta |
| Matkapulssi | 16 | nopeus- ja matkapulssi |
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

- Debounce-oletus on `35 ms`.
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
