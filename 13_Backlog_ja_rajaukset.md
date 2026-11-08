# 13. Backlog ja rajaukset

Tälle sivulle kirjataan vain päätökset, joita nykyinen toiminnallinen määrittely ei vielä ratkaise. Jo määriteltyä toimintoa ei merkitä backlogiksi.

## 13.1 Lähimmät avoimet päätökset

- Maalituloksen poistuminen näytöltä ja mahdolliset myöhemmät lisätiedot. Ensimmäisen toteutuksen sisältö ja järjestys (`MAALI`, `HH:MM:SS`, `YHTEENSÄ n`) on määritelty.
- Näyttöprofiilin tarkat pikselimitat JC4827W543N-portille.
- Automaattisen trip-tarkkuuden 29/31 km/h rajojen ja 1500 ms viiveen testaus oikeassa autossa.
- LilyGO 320×170 -profiilin supistussäännöt sekä luettavuus todelliselta katseluetäisyydeltä.
- Tarvitaanko myöhemmin kahden samanaikaisen ulkoisen tripnäytön tuki.
- Ulkoisen tripnäytön 5 V virtapolun kuormitettavuus, UART-häiriönsieto, päivitystaajuus ja mahdollinen myöhempi RS-485.
- Ulkoisen tripnäytön kotelopainikkeen, RJ45-liittimen ja vedonpoiston lopullinen mekaaninen toteutus.
- Ulkoisen näytön paikallisen tarkkuusasetuksen huoltokäyttöliittymä.
- Kesken olevan pistevälin pulssit, tripit ja koko tapahtumaloki kattava
  täydellinen crash-safe palautus nykyisen siirtymäkohtaisen snapshotin lisäksi.
- Pysyvien asetusten skeemaversio ja migraatiopolitiikka.

## 13.2 Myöhemmät ominaisuudet

- Puuttuneen vaihtopisteen ja yli kolmen sekunnin jälkeen havaitun tuplapainalluksen korjaus.
- AT-pisteiden mahdollinen pisteytys, jos kilpailusäännöt sitä myöhemmin vaativat.
- Lisänäytöt ja erilliset indikaattorit.
- Ajomääräysten tuonti tai vienti ulkoisesta tiedostosta.

## 13.3 Nykyiset rajaukset

- Vaihtopisteitä arvioidaan olevan alle 200; nykyinen määrittely ei aseta kovaa käyttäjärajaa.
- Ajomääräyksessä pitää olla vähintään yksi pisteväli ja yksi maali.
- TIME-arvo on 1–3599 s.
- SPEED on kaksinumeroinen kokonaisluku 1–99 km/h.
- Mittis on positiivinen kokonaislukumäärä metrejä.
- Kosketusnäyttö ei ole kilpailukäytön edellytys.

## 13.4 Version 0.1.2 varmennusrajat

Versio 0.1.2 perustuu tämän Codex-keskustelun viimeisimpään työpuuhun ja
sisältää issueiden #6–#12 toteutukset; #12 on #7:n ali-issue. Native-testit 147/147 sekä
`esp32s3-ili9488-main`- ja `lilygo-main`-käännökset ovat läpäisseet 8.11.2026.
ESP32-S3/ILI9488-versio on asennettu COM7:n kautta kohdelaitteeseen; kirjoitetut
flash-alueet tarkistuivat ja käyttäjä vahvisti version toimivaksi. Kattava fyysinen
pulssigeneraattorikoe, virtakytkimen ja kaikkien herätyspainikkeiden erillinen
laitetesti sekä autotesti ovat edelleen tekemättä. Verified-merkintä ei ole
turvallisuussertifiointi.
