# 5. Tilat ja jakson kulku

## 5.1 Laitteen käyttötilat

1. `POWER_OFF`: laitteessa ei ole sähköä.
2. `DISPLAY_OFF`: laite käy ja kaikki laskenta, kello, matka ja tapahtumat jatkuvat, mutta näyttö on pois.
3. `DISPLAY_ON`: laite käy ja näyttö on päällä.

Ensimmäisellä käyttökerralla asetetaan kellonaika. Sen jälkeen laite avautuu ajonäyttöön. Näytön sammuttaminen ei pysäytä kilpailua.

## 5.2 Kilpailun päätilat

| Tila | Kooditunniste | Kuvaus |
|---|---|---|
| Ei kilpailua | `IDLE` | Perusnäyttö ja valikko ovat käytettävissä. |
| Lähtöä odotetaan | `WAIT_START` | Lähtöaika on tiedossa; aikaero muodostuu suhteessa siihen. |
| Jakso käynnissä | `RUNNING` | TIME/SPEED-laskenta ja pistevälin vaihto toimivat. |
| JAT-tulos | `JAT_RESULT` | Tuloaika ja lopullinen aikaero on jäädytetty. |
| Lähtöaikaa muokataan | `EDIT_START_TIME` | Seuraavan jakson aikaa ehdotetaan tai korjataan. |
| Kilpailu päättynyt | `FINISHED` | Maali on hyväksytty ja laskenta päättynyt. |

Valikko- ja ilmoitusnäkymät ovat päätilan päälle tulevia UI-tiloja. AT ei vaihda kilpailun päätilaa.

## 5.3 Lähtö

- Lähdössä ei paineta vaihtopistenappia.
- Kun lähtöaika on asetettu, aikaero voidaan näyttää jo ennen lähtöä ennakkona.
- Ennen lähtöä näytettävä arvo on aika seuraavan jakson alkuun. Ensimmäisen
  pistevälin ihanneaikaa ei lisätä ennen vaihtopistepainallusta tai ensimmäistä
  liikkeen muodostavaa matkapulssia.
- Lähtöhetkellä jakso jatkuu saumattomasti `RUNNING`-tilaan.
- Jos hyväksytty lähtöaika on menneisyydessä, laskenta tehdään takautuvasti tallennetusta historiasta eikä myöhästymistä hyvitetä.
- Ennen lähtöaikaa ajettu kilpailumatka huomioidaan sivun [Kilpailutyyppi](6_Kilpailutyyppi_EMIT_ja_ei_EMIT) määrittelemästä fyysisestä nollapisteestä alkaen.

## 5.4 Normaali vaihtopiste

Vaihtopistenapin lyhyt vapautus:

1. tallentaa tapahtuman kellonajan, matkat ja laskentatilan
2. päättää nykyisen pistevälin
3. aktivoi seuraavan pistevälin
4. nollaa vain sisäisen `segmentDistance`, ei jakson kumulatiivista aikaeroa eikä käyttäjän tripiä.

Aikaero pysyy kumulatiivisena koko jakson ajan.

### Välitön peruminen

Normaali vaihtopiste voidaan perua noin kolmen sekunnin ajan. Näytetään `← = PERU`; vasen palauttaa vaihtopistettä edeltäneen laskentatilan ja merkitsee tapahtuman perutuksi. JAT-painallusta ei voi perua.

## 5.5 AT

- AT-painikkeen vapautus tallentaa AT-tapahtuman sekunnin tarkkuudella.
- AT ei katkaise pisteväliä, jaksoa, aikaa tai matkaa.
- Painallushetken `HH:MM:SS` näytetään aikaeron paikalla.
- Jos AT-aika on näkyvissä, seuraava AT-painallus piilottaa sen muuttamatta
  tapahtumalokia. Kun AT-aika ei ole näkyvissä, painallus luo uuden AT-tapahtuman.
- AT-näyttömatkan laskenta alkaa, kun nopeus on enintään 3,6 km/h yhtäjaksoisesti yhden sekunnin ajan.
- Näyttö poistuu, kun eteen- ja taaksepäin ajetun matkan itseisarvoinen kertymä saavuttaa `atDisplayDistanceM`-arvon.
- `atDisplayDistanceM` on 1–20 m, oletus 10 m.

## 5.6 JAT

JAT saavutetaan vaihtopistenapin lyhyellä vapautuksella:

1. viimeinen pisteväli ja jakso päätetään
2. painallushetken kellonaika tallennetaan `arrivalClockTime`-arvoksi
3. näkyvä aikaero pysäytetään ja tallennetaan `finalDeltaSeconds`-arvoksi
4. jakson pisteet lasketaan ja tallennetaan
5. siirrytään `JAT_RESULT`-tilaan.

JAT-tulos näyttää [näyttömäärittelyn](4_Naytto_kilpailutila) mukaisesti pysäytetyn tuloajan ja aikaeron. Ihanneaikaa ei näytetä. Tulos näkyy oletuksena viisi sekuntia; oikea ohittaa sen.

Tuloksen jälkeen:

1. muodostetaan kilpailutyypin ja JAT-tyypin mukainen lähtöaikaehdotus
2. käyttäjä muokkaa tarvittaessa minuutteja
3. aika hyväksytään JAT-tyypin mukaisella painikkeella
4. JAT-tuloaikaa ei enää näytetä
5. valmistuneen jakson kertymät nollataan, normaali aikaeronäyttö palaa ja
   alkava pisteväli näkyy seuraavan pistevälin kentässä
6. uuden jakson aika alkaa elää heti hyväksyttyyn lähtöaikaan suhteutettuna;
   tuleva lähtö näkyy ennakkona, mennyt lähtö myöhänä, ja pisteväli aktivoituu
   lähtöhetkellä.

`EMIT_JAT_OFFSET` on poikkeus kohtiin 1–3: kompu laskee ja hyväksyy uuden
lähtöajan automaattisesti jo JAT-painalluksesta. JAT-tulos saa jäädä näkyviin
asetetuksi ajaksi overlayna, mutta kilpailumoottori ei odota käyttäjän
hyväksyntää.

Vaihtopistenappi ei tee normaalia vaihtopistettä hyväksymisen ja lähtöajan välillä. Hyväksyttyä aikaa voi korjata ennen lähtöä lyhyellä oikealla; vanha aika pysyy voimassa uuden hyväksymiseen asti.

Jos lähtöaika täyttyy muokkausnäkymässä, ehdotettu aika vilkkuu 0,5 s näkyvissä ja 0,5 s piilossa, kunnes se hyväksytään tai muokkaus hylätään.

## 5.7 Lähtöajan ehdotus

- Yhden leiman EMITin `EMIT_JAT_OFFSET` (`JAT+AIKA`): uusi lähtöaika on tarkka
  tuloaika + ajomääräyksen kokonaiset lisäminuutit. Sekunnit säilyvät myös
  vuorokauden vaihtuessa, eikä käyttäjältä kysytä hyväksyntää.

- Jos seuraavaan tasaminuuttiin on vähintään 20 sekuntia, ehdotetaan sitä.
- Jos aikaa on alle 20 sekuntia, ehdotetaan sitä seuraavaa tasaminuuttia.
- Tasan 20 sekuntia hyväksyy seuraavan tasaminuutin.
- Kursori on minuuteissa. Ylös lisää ja alas vähentää yhden minuutin; tunnit vaihtuvat ylivuodossa.
- Oikea hyväksyy, paitsi jos JAT-tyyppi määrää vaihtopistenapin hyväksyntään.
- Vasen hylkää muutoksen.

## 5.8 Maali

Maalin vaihtopistepainallus toimii jakson päättämisen osalta kuten JAT, mutta:

- kilpailu siirtyy `FINISHED`-tilaan
- uutta lähtöaikaa ei ehdoteta
- kokonaispisteet lasketaan
- maalitulos näytetään, kun sen sisältö on määritelty.
