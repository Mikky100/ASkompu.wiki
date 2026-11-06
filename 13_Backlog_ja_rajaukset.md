# 13. Backlog ja rajaukset

Tälle sivulle kirjataan vain päätökset, joita nykyinen toiminnallinen määrittely ei vielä ratkaise. Jo määriteltyä toimintoa ei merkitä backlogiksi.

## 13.1 Lähimmät avoimet päätökset

- Maalituloksen poistuminen näytöltä ja mahdolliset myöhemmät lisätiedot. Ensimmäisen toteutuksen sisältö ja järjestys (`MAALI`, `HH:MM:SS`, `YHTEENSÄ n`) on määritelty.
- Näyttöprofiilin tarkat pikselimitat JC4827W543N-portille.
- LilyGO 320×170 -profiilin supistussäännöt sekä luettavuus todelliselta katseluetäisyydeltä.
- Tarvitaanko myöhemmin kahden samanaikaisen ulkoisen tripnäytön tuki.
- Ulkoisen tripnäytön 5 V virtapolun kuormitettavuus, UART-häiriönsieto, päivitystaajuus ja mahdollinen myöhempi RS-485.
- Ulkoisen tripnäytön kotelopainikkeen, RJ45-liittimen ja vedonpoiston lopullinen mekaaninen toteutus.
- Ulkoisen näytön paikallisen tarkkuusasetuksen huoltokäyttöliittymä.
- Täydellisen sähkökatkon aikainen runtime-tilan palautus ja tapahtumalokin eheys.
- Pysyvien asetusten skeemaversio ja migraatiopolitiikka.

## Vahvistetut muutokset: toteutus ja testaus kesken

- [Issue #8: sisäisen tripnäytön nopeusperusteinen 1 m / 10 m näyttötarkkuus](https://github.com/Mikky100/ASkompu/issues/8). Toiminnallinen päätös on vahvistettu [näyttömäärittelyssä](4_Naytto_kilpailutila#43-tripin-näyttötarkkuus): yli 31 km/h / alle 29 km/h yhtäjaksoisesti 1500 ms; välialueella tila säilyy. Alle 10 km:n matka säilyttää kolme desimaalia, mutta 10 m -tilassa metrin numeropaikka on nolla (2343 m ja 2349 m → `2.340`). Vähintään 10 km:n esitystapa säilyy ennallaan. Seurattavana ovat toteutus, raja- ja viivetestit sekä toiminnan ja luettavuuden varmistus oikeassa autossa. Rajat ja viive eivät ole avoimia toiminnallisia päätöksiä.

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
