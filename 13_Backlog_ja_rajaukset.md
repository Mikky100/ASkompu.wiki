# 13. Backlog ja rajaukset

Tälle sivulle kirjataan vain päätökset, joita nykyinen toiminnallinen määrittely ei vielä ratkaise. Jo määriteltyä toimintoa ei merkitä backlogiksi.

## 13.1 Lähimmät avoimet päätökset

- Maalituloksen tarkka sisältö, järjestys ja poistuminen näytöltä.
- Näyttöprofiilien tarkat pikselimitat ja fontit JC4827W543N- ja 480×320-porteille.
- Automaattisen trip-tarkkuuden 29/31 km/h rajojen ja 1500 ms viiveen testaus oikeassa autossa.
- LilyGO 320×170 -profiilin supistussäännöt.
- Ulkoisen tripnäytön sähköinen rajapinta, pinnijärjestys, häiriönsieto ja päivitystaajuus.
- Täydellisen sähkökatkon aikainen runtime-tilan palautus ja tapahtumalokin eheys.
- Pysyvien asetusten skeemaversio ja migraatiopolitiikka.

## 13.2 Myöhemmät ominaisuudet

- Trip 2 / Trip B sekä sen näyttö- ja nollausvalinnat.
- Puuttuneen vaihtopisteen ja yli kolmen sekunnin jälkeen havaitun tuplapainalluksen korjaus.
- Ajan manuaalinen yleiskorjaus erillisen lähtöaikakorjauksen lisäksi.
- AT-pisteiden mahdollinen pisteytys, jos kilpailusäännöt sitä myöhemmin vaativat.
- Lisänäytöt ja erilliset indikaattorit.
- Ajomääräysten tuonti tai vienti ulkoisesta tiedostosta.

## 13.3 Nykyiset rajaukset

- Vaihtopisteitä arvioidaan olevan alle 200; nykyinen määrittely ei aseta kovaa käyttäjärajaa.
- Ajomääräyksessä pitää olla vähintään yksi pisteväli ja yksi maali.
- TIME-arvo on 1–3599 s.
- SPEED on positiivinen tasaluku km/h.
- Mittis on positiivinen kokonaislukumäärä metrejä.
- Kosketusnäyttö ei ole kilpailukäytön edellytys.
