# Navigointi ja kilpailutoiminnot – koottu määrittely

> Tila: koodausta edeltävä toiminnallinen määrittely. Tämä sivu kokoaa navigoinnista, painikkeista, AT/JAT-toiminnoista, tiekatkosta, lisämääräyksestä, aikalaskennasta, tripistä ja valinnaisesta lisänäytöstä tehdyt päätökset. Näyttöjen tarkka asettelu ja erikokoisten näyttöjen näkymät määritellään myöhemmin.

## 1. Perusperiaatteet

- Ylös/alas selaavat tai muuttavat arvoa. Oikea avaa, jatkaa tai hyväksyy. Vasen (`←`) palaa tai peruuttaa.
- Pitkä vasen keskeyttää toiminnon ja palauttaa ajonäyttöön, ellei toiminnolle ole määritelty vahvistusta.
- Trip-nollaus toimii kaikissa tiloissa ilman vahvistusta.
- Kaikki asetukset säilytetään pysyvästi. Täydelliseen sähkökatkoon varautuminen ei kuulu tähän vaiheeseen.

## 2. Laitteen käyttötilat

1. Sähköt pois.
2. Sähköt päällä, näyttö/virtanappi pois: näyttö on pois, mutta kello, kilpailu, matka ja tapahtumat jatkuvat.
3. Sähköt ja näyttö päällä.

Ensimmäisellä käyttökerralla kysytään kellonaika. Kun kello on asetettu, laite avautuu ajonäyttöön. Näytön sammuttaminen ei pysäytä laskentaa.

## 3. Painikkeet ja alustava GPIO-jako

| Toiminto | GPIO | Tapahtuma |
|---|---:|---|
| Vasen | 1 | takaisin/peruuta; pitkä keskeyttää |
| Ylös | 2 | edellinen/kasvata |
| Alas | 3 | seuraava/pienennä |
| Oikea | 10 | avaa/seuraava/hyväksy |
| Vaihtopiste | 11 | lyhyt vapautettaessa; pitkä avaa lisämääräys/tiekatko-valinnan |
| AT | 12 | vapautettaessa |
| Peruutussignaali | 13 | aktiivisena matka taaksepäin |
| Trip-nollaus | 14 | nollaa näkyvän tripin |
| Matkapulssi | 16 | nopeus- ja matkapulssi |

Debounce on lähtökohtaisesti 35 ms. Vaihtopisteen pitkä painallus tunnistetaan lähtökohtaisesti 1200 ms kohdalla. Ylös/alas saa toistaa pitkään painettaessa.

## 4. Ajonäytön ja päävalikon navigointi

- Ajonäytössä ylös avaa päävalikon viimeisestä ja alas ensimmäisestä kohdasta.
- Päävalikko kiertää. Ylös/alas vaihtavat kohtaa, oikea avaa ja vasen palaa ajonäyttöön.
- Vanha `KAKSI`-kohta poistetaan.
- Keskeneräisen ajomääräyksen syötössä pitkä vasen kysyy keskeytyksen, jos maalia ei ole määritelty: vasen = ei, oikea = kyllä.
- Kilpailun aikana ajomääräystä muokattaessa pitkä vasen hylkää vain keskeneräisen pistevälimuutoksen. Aiemmin hyväksytyt muutokset jäävät voimaan.

## 5. Ajan ja matkan perusmalli

- Plus = ennakossa, nolla = ihanneajassa, miinus = myöhässä.
- `aikaero = ihanneaika − toteutunut aika`.
- Parametrilla valitaan sekuntinäyttö (`+75`) tai minuutit ja sekunnit (`+01:15`). Minuutit voivat ylittää 60.
- Matkan ja nopeuden mittaus jatkuu aina. Ennen lähtöaikaa ajettu matka huomioidaan keskinopeuslaskennassa ja toteutunut jaksoaika saa olla negatiivinen.
- Takautuvasti hyväksytty lähtöaika laskee ajan ja keskinopeusvertailun uudelleen tallennetusta historiasta.

## 6. Mittarikerroin ja peruutus

Mittarikerroin esitetään millimetreinä per pulssi: `1000` = 1000 mm/pulssi = 1 m/pulssi. Tiheälle ABS-signaalille tarvitaan desimaalitarkkuutta; sisäinen arvo voidaan tallentaa esimerkiksi sadasosamillimetreinä. Ulkoista pulssinpuolittajaa ei lähtökohtaisesti tarvita, mutta anturin sähköinen sovitus määritellään laitteistosuunnittelussa.

Peruutussignaali vähentää matkaa. Sisäisesti erotetaan fyysinen kokonaismatka, aktiivisen jakson kilpailumatka ja käyttäjän nollattava trip.

## 7. Pistevälit ja ajomääräys

Ajomääräys sisältää vähintään yhden pistevälin. Pistevälillä on alku- ja loppupiste, määräystyyppi (ajoaika tai keskinopeus), arvo, lopputyyppi (vaihtopiste/JAT/maali), JAT-tyyppi ja tarvittavat JAT-parametrit.

Ennen kilpailua muokkaus alkaa ensimmäisestä pistevälistä ja kilpailun aikana aktiivisesta. Yksittäisiä pistevälejä voi korjata. Hyväksytty muutos jää voimaan siirryttäessä eteenpäin.

## 8. Vaihtopistenappi

Lyhyt tapahtuma syntyy, kun painike vapautetaan ennen pitkän painalluksen rajaa. Pitkä painallus ei muodosta vaihtopistettä. Normaalissa vaihtopisteessä seuraava määräys tulee voimaan. Maalissa avataan myöhemmin määriteltävä maalitulos.

Vaihtopiste voidaan perua noin 3 sekunnin ajan: näytetään `← = PERU`; vasen palauttaa edellisen laskentatilan. Tämän jälkeen erillistä perumista ei ole, vaan tarvittava korjaus tehdään tiekatkolla.

## 9. AT

- AT voidaan painaa missä tahansa kilpailun aikana eikä se katkaise pisteväliä tai laskentaa.
- Tapahtuma syntyy vapautuksesta ja aika tallennetaan sekunnin tarkkuudella.
- Näytetään `HH:MM:SS` normaalin pistenäytön paikalla.
- Uusi AT-painallus 3 sekunnin kuluessa peruu edellisen eikä muodosta uutta AT:ta.
- Näyttömatka alkaa, kun nopeus on enintään 3,6 km/h yhtäjaksoisesti 1 sekunnin.
- Näyttö poistuu yhteisen AT/JAT-parametrin mukaisen itseisarvoisen matkan jälkeen. Sekä eteen- että taaksepäin ajettu matka kertyy.
- AT/JAT-näyttömatka on 1–20 m yhden metrin askelin, oletus 10 m.
- Erillistä EMIT-AT-tilaa ei tarvita.

AT:sta tallennetaan ainakin kellonaika, kilpailuaika, jakso ja pisteväli, määräys, kokonaismatka, trip, jakson matka, nopeus, ihanneaika, aikaero ja peruutussignaalin tila.

## 10. JAT:n yhteinen kulku

JAT saavutetaan vaihtopistenapilla eikä JAT-painallusta voi perua.

1. Päätetään jakso ja tallennetaan lopullinen aikaero.
2. Samalla ruudulla näytetään jakson lopullinen aikaero ja JAT-saapumisaika `HH:MM:SS`; EMIT-kilpailussa aika voidaan kirjata kilpailukorttiin.
3. Tulos näkyy oletuksena 5 s; oikea ohittaa sen. Aika on parametrisoitava 0–20 sekuntiin yhden sekunnin askelin.
4. Ehdotetaan uutta lähtöaikaa.
5. Hyväksymisen jälkeen JAT-tuloaikaa ei enää näytetä ja palataan normaaliin aikaeronäyttöön.
6. Seuraava jakso käynnistyy automaattisesti määritettynä lähtöaikana.
7. Vaihtopistenappi ei tee mitään hyväksymisen ja lähtöajan välillä.

Jos lähtöaika täyttyy muokkausnäkymässä, aika vilkkuu 0,5 s näkyvissä / 0,5 s piilossa, kunnes se hyväksytään tai muokkaus hylätään. Menneen ajan hyväksyminen käynnistää laskennan takautuvasti.

## 11. Lähtöajan ehdotus ja korjaus

- Seuraavaa tasaminuuttia ehdotetaan, jos siihen on vähintään 20 s; muuten sitä seuraavaa. Tasan 20 s hyväksyy seuraavan minuutin.
- Kursori on minuuteissa. Ylös lisää ja alas vähentää minuutin. Tunnit vaihtuvat minuuttien ylivuodossa.
- Oikea hyväksyy.
- Hyväksyttyä aikaa voi korjata ennen lähtöä lyhyellä oikealla. Vanha aika pysyy voimassa uuden hyväksymiseen asti; `←` hylkää korjauksen.
- Lähtöaikaa voi korjata myös lähdön jälkeen erillisestä valikkotoiminnosta.
- Takautuva aikakorjaus ei siirrä matkan fyysistä nollapistettä.

## 12. JAT-tyypit

### 12.1 Miehitetty JAT

Kompu ehdottaa 20 sekunnin ehdon täyttävää tasaminuuttia. Asemalta saatu aika muokataan ja hyväksytään oikealla.

### 12.2 EMIT-JAT ja lisäaika

Ajomääräyksessä annetaan lisäaika, esimerkiksi +2 min. Ehdotus on JAT-painalluksen aika plus lisäaika. Arvoa voi muuttaa alkuperäisestä ehdotuksesta −2...+2 min. Aika hyväksytään vaihtopistenapin uudella lyhyellä painalluksella, joka ei muodosta vaihtopistettä. Aika saa olla menneisyydessä virheen korjaamiseksi.

### 12.3 EMIT-JAT + EMIT-MLA

Kompu ehdottaa tasaminuuttia. MLA:lta saatu aika muokataan ja hyväksytään oikealla MLA-pisteessä.

### 12.4 EMIT-JAT + EMIT-ULA

Kompu ehdottaa tasaminuuttia. Ajan pitää olla vähintään 20 s JAT-painalluksesta. Minuutteja voi selata eteenpäin myös jonotilanteessa. Aika hyväksytään oikealla ULA-pisteessä.

JAT:n ja erillisen ULA-/MLA-pisteen välinen matka on jaksojen ulkopuolista JAT-aluetta.

## 13. Jakson ja tripin nollapiste

- Tavallisella JAT:lla ja EMIT-JAT+lisäaika-tapauksessa jakson nollapiste on JAT.
- Erillisessä ULA-/MLA-tapauksessa nollapiste on ULA-/MLA-piste, jossa aika hyväksytään.
- Jos lähtöaikaa ei ole hyväksytty, trip nollataan jo JAT-painalluksesta.
- Trip nollataan aina uudelleen varsinaisessa lähtöpisteessä. Automaattinen JAT-tripnollaus on aina käytössä.
- Takautuva aikakorjaus ei nollaa tripiä eikä siirrä nollapistettä.
- Ennen lähtöaikaa ajettu matka säilytetään ja huomioidaan keskinopeuslaskennassa.

## 14. Lisämääräys ja tiekatko

Pitkä vaihtopistepainallus avaa valinnan `LISÄMÄÄRÄYS` (oletus) / `TIEKATKO`. Ylös/alas vaihtaa, oikea avaa ja vasen peruuttaa.

### 14.1 Lisämääräys

- Korvaa valitun pistevälin tai pistevälialueen aika-ajolla.
- Ajoaika on `MM:SS`, sallittu `00:01–59:59`; `00:00` ei kelpaa.
- Muutos voi alkaa aktiivisen tai tulevan pistevälin alusta ja päättyä valittuun seuraavaan pisteeseen, ei seuraavan JAT:n tai maalin jälkeen.
- Muutos ei voi ulottua aktiivista pisteväliä edeltävään menneisyyteen.
- Aktiivinen väli lasketaan heti uudelleen tallennetusta alkupisteen ajasta ja matkasta.
- Tulevia jaksoja koskeva laajempi muutos tehdään ajomääräyksen muokkauksena.

### 14.2 Tiekatko

1. Valitaan 11, 21 tai 31 min; oletus 11.
2. Näytetään pisteväli, esimerkiksi `33 → 34`.
3. Alkupiste on aktiivisen pistevälin alku; ylös/alas muuttaa loppupistettä.
4. Loppupiste ei saa olla seuraavan JAT:n tai maalin jälkeen.
5. Oikea hyväksyy.

Tiekatko alkaa edellisen vaihtopisteen painalluksesta ja voi korvata käynnissä olleen keskinopeusmääräyksen aika-ajolla. Kompu laskee aikoja; se ei käsittele tiekatkon syytä, kilpailukorttia tai ilmoittamista.

## 15. Tapahtumaloki

AT-, vaihtopiste-, JAT-, lähtöaika-, lisämääräys-, tiekatko- ja peruutustapahtumista säilytetään historia. Tallennetaan soveltuvin osin tapahtumatyyppi ja järjestysnumero, kellonaika, kilpailu- ja jaksoaika, jakso ja pisteväli, vanha ja uusi määräys, kokonaismatka, trip ja jakson matka, nopeus, ihanneaika, aikaero, peruutussignaali, alkuperäinen ehdotus, käyttäjän korjaus ja peruttu-merkintä.

## 16. Valinnainen ulkoinen tripnäyttö (vaihe 2)

- Ensimmäinen vaihe toimii ilman lisänäyttöä.
- Liitäntä alle metrin kaapelilla, alustavasti I²C tai SPI. CAT6/RJ45 käy fyysisesti, mutta liitäntä ei ole Ethernet ja merkitään selvästi.
- Näyttö saa virran ASkompulta eikä sitä kytketä virtojen ollessa päällä.
- Näyttää vain nelinumeroisen tripin kilometreinä; piste toimii desimaalipilkkuna.
- Paikallinen kytkin valitsee 1 m / 10 m tarkkuuden.
- Paikallinen painike nollaa tripin painettaessa ja vapautettaessa: trip pysyy nollassa painalluksen ajan ja alkaa kertyä vapautuksesta.
- Näyttö näyttää aina uusimman arvon vakioaikaisella päivityksellä; nopeusportaita ei tarvita.

Liitäntä, pinnijärjestys, moduuli, häiriönsieto ja päivitystaajuus määritellään myöhemmin.

## 17. Seuraava määrittelyvaihe

Ennen näyttökoodausta määritellään erikseen jokaisen tilan tarkka sisältö, tietojen prioriteetit, parametroitavat arvot, erikokoisten näyttöjen ratkaisut, LilyGo-prototyypin ja muiden näyttöjen asettelut, lisänäytön sähköinen rajapinta sekä maalituloksen sisältö ja laskenta.
