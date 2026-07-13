# 3. Laitteisto ja painikkeet

## Prototyyppialustat

| Portti | Näyttö | Rooli |
|---|---|---|
| `JC4827W543N` | 4,3 tuumaa, 480×272, ESP32-S3 | Ensisijainen integroitu prototyyppi |
| `ESP32S3_SPI480x320` | erillinen ESP32-S3 ja 4,0 tuuman 480×320 SPI-TFT | Ensisijainen modulaarinen prototyyppi |
| `LILYGO_TDISPLAY_S3` | 1,9 tuumaa, 320×170 vaakasuunnassa | Logiikan ja supistetun layoutin prototyyppi; liian pieni varsinaiseen autokäyttöön |

Core-logiikka ei saa riippua näytön resoluutiosta tai ohjainpiiristä. Näyttöportti toteuttaa [DisplayModelin](Codex_04_ViewModel_ja_UI) valitulle laitteelle.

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
| Trip-nollaus | 14 | nollaa näkyvän tripin ilman vahvistusta |
| Matkapulssi | 16 | nopeus- ja matkapulssi |
| Jalkanollaus | porttikohtainen | rinnakkainen ulkoinen trip-nollaus |

Erillistä TK-nappia ei tässä määrittelyssä ole. TK avataan vaihtopistenapin pitkällä painalluksella.

## Painikkeiden fyysinen toteutus

- Painikkeiden MUST antaa sormessa tuntuva mekaaninen naksahdus.
- Nuoliryhmä sijoitetaan näytön oikean alakulman alapuolelle.
- Vaihtopiste-, AT- ja trip-nollauspainikkeet sijoitetaan erilleen toisistaan ja nuoliryhmästä.
- Kriittisten painikkeiden muodon tai sijainnin SHOULD erottua niin, että niitä voi käyttää katsomatta.
- Kosketusnäyttö MAY olla prototyypissä, mutta kilpailutoiminto ei saa edellyttää sitä.

## Nappitapahtumat

- Debounce-oletus on `35 ms`.
- Vaihtopisteen pitkän painalluksen oletusraja on `1200 ms`.
- Lyhyt vaihtopistetapahtuma syntyy vapautuksessa. Pitkä painallus ei saa muodostaa vaihtopistettä.
- Ylös/alas: lyhyt painallus tekee yhden askeleen. Pitkä painallus tekee heti yhden askeleen ja aloittaa `longPressDelayMs`-viiveen jälkeen toiston nopeudella `repeatRateHz`.
- Toistolla on vain yksi nopeustaso.
- Trip-nollaus toimii kaikissa käyttötiloissa ilman vahvistusta.

Alustavat GPIO:t ovat porttikohtaisia oletuksia, eivät core-rajapinnan pysyviä arvoja.
