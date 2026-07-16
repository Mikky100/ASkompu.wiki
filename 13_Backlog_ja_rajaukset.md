# 13. Backlog ja rajaukset

Tälle sivulle kirjataan vain päätökset, joita nykyinen toiminnallinen määrittely ei vielä ratkaise. Jo määriteltyä toimintoa ei merkitä backlogiksi.

## 13.1 Lähimmät avoimet päätökset

- Maalituloksen poistuminen näytöltä ja mahdolliset myöhemmät lisätiedot. Ensimmäisen toteutuksen sisältö ja järjestys (`MAALI`, `HH:MM:SS`, `YHTEENSÄ n`) on määritelty.
- Näyttöprofiilien tarkat pikselimitat ja fontit JC4827W543N- ja 480×320-porteille.
- Automaattisen trip-tarkkuuden 29/31 km/h rajojen ja 1500 ms viiveen testaus oikeassa autossa.
- LilyGO 320×170 -profiilin supistussäännöt sekä luettavuus todelliselta katseluetäisyydeltä.
- Trip 2:n tarkka sijoittelu pääkompun näkymiin.
- Tarvitaanko myöhemmin kahden samanaikaisen ulkoisen tripnäytön tuki.
- Ulkoisen tripnäytön 5 V virtapolun kuormitettavuus, UART-häiriönsieto, päivitystaajuus ja mahdollinen myöhempi RS-485.
- Ulkoisen tripnäytön kotelopainikkeen, RJ45-liittimen ja vedonpoiston lopullinen mekaaninen toteutus.
- Ulkoisen näytön paikallisen tarkkuusasetuksen huoltokäyttöliittymä.
- Täydellisen sähkökatkon aikainen runtime-tilan palautus ja tapahtumalokin eheys.
- Pysyvien asetusten skeemaversio ja migraatiopolitiikka.

## 13.2 Myöhemmät ominaisuudet

- Puuttuneen vaihtopisteen ja yli kolmen sekunnin jälkeen havaitun tuplapainalluksen korjaus.
- Ajan manuaalinen yleiskorjaus erillisen lähtöaikakorjauksen lisäksi.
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
