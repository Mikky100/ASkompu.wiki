# ASkompu – kilpailupäivän pikaohje

Tämä ohje kokoaa kilpailussa tavallisesti tarvittavat toiminnot. ASkompu 0.1.0
on prototyyppi: se auttaa ajan ja matkan laskennassa, mutta ei korvaa
liikennesääntöjä, kilpailun sääntöjä, ajomääritteitä eikä kilpailijan harkintaa.
Kilpailun viimeinen hyväksytty etenemissiirtymä palautuu sähkökatkon jälkeen.
Kesken olevan pistevälin sen jälkeisiä pulsseja, trippejä tai koko tapahtumahistoriaa
ei palauteta.

## 1. Painikkeet

| Painike | Tavallinen toiminto |
|---|---|
| Ylös / alas | selaa valikkoa tai muuta arvoa |
| Oikea | avaa, jatka tai hyväksy |
| Vasen | palaa tai peruuta |
| Vaihtopiste, lyhyt | hyväksy saavutettu vaihtopiste |
| Vaihtopiste, pitkä | avaa `LISÄMÄÄRÄYS` / `TIEKATKO` |
| AT | tallenna AT:n tuloaika |

Ajonäytössä ylös tai alas avaa valikon. Pitkä vasen keskeyttää avoimen
toiminnon ja palaa ajonäyttöön. Erillistä Menu- tai OK-painiketta ei ole.

## 2. Ennen ajoa

1. Kytke laitteeseen virta.
2. Syötä kellonaika. Nykyinen prototyyppi kysyy ajan jokaisella käynnistyksellä.
3. Tarkista päävalikosta `KERROIN`.
4. Avaa `AJOMÄÄRÄYS`.
   - Jos ajomääräystä ei ole, uuden ajomääräyksen syöttö alkaa suoraan.
   - Jos ajomääräys on jo tallennettu, valitse `UUSI AJOMÄÄRÄYS` tai
     `MUOKKAA AJOMÄÄRÄYS`. Oletus on `UUSI AJOMÄÄRÄYS`.
5. Tarkista kilpailutyyppi, lähtöaika, TIME-/SPEED-/MITTIS-välit, JAT:t ja maali.

`UUSI AJOMÄÄRÄYS` rakentaa uuden ajomääräyksen ja korvaa vanhan vasta, kun uusi
määräys on valmis, kelvollinen ja tallennettu. `MUOKKAA AJOMÄÄRÄYS` avaa
nykyisen ajomääräyksen selaamisen ja korjaamisen.

## 3. Lähtö

- Lähtöhetkellä ei paineta vaihtopistepainiketta.
- ASkompu odottaa syötettyä lähtöaikaa ja aloittaa ensimmäisen pistevälin
  automaattisesti lähtöhetkellä.
- Ennen lähtöä aikaero voi jo näyttää ennakkoa tai myöhää suhteessa
  lähtöaikaan.

## 4. Ajon aikana

- Aikaero on kumulatiivinen koko jaksolta.
- Positiivinen aikaero tarkoittaa ennakkoa ja negatiivinen myöhää.
- Vaihtopisteessä paina vaihtopistepainiketta lyhyesti. Seuraava pisteväli
  aktivoituu.
- Tavallisen vaihtopisteen voi perua vasemmalla noin kolmen sekunnin ajan.
  JAT- tai maalipainallusta ei voi perua.
- Tripin nollaus ei nollaa kilpailun sisäistä matkaa tai aikaeroa.

## 5. Muutokset matkalla

### Ajoajan lisäys tai vähennys – `AIKA+-`

1. Paina käynnissä olevalla jaksolla oikeaa.
2. Muuta korjausta ylös/alas 10 sekunnin askelin.
3. Hyväksy oikealla tai peru vasemmalla.

Hyväksytty korjaus muuttaa jakson kumulatiivista ihanneaikaa ja aikaeroa sekä
tallentuu tapahtumiin.

### Matkan miinustus – `MIINUSTUS`

1. Käytä toimintoa vain SPEED-välillä.
2. Paina ajonäytössä vasenta, kun vaihtopisteen perumisaika ei ole aktiivinen.
3. Kun `MIINUSTUS` näkyy, eteenpäin tulevat matkapulssit vähentävät matkaa.
4. Paina vasenta uudelleen, jos haluat lopettaa miinustuksen ennen seuraavaa
   vaihtopistettä.

Miinustus päättyy automaattisesti vaihtopisteessä tai ajonäkymästä
poistuttaessa.

### Lisämääräys tai lisäajo-ohje

ASkompussa kilpailussa saatu lisämääräys ja lisäajo-ohje syötetään samalla
`LISÄMÄÄRÄYS`-toiminnolla:

1. Paina vaihtopistepainiketta pitkään. Pitkä painallus ei hyväksy
   vaihtopistettä.
2. Valitse `LISÄMÄÄRÄYS`.
3. Syötä paperissa annettu korvaava ajoaika.
4. Valitse muutoksen alku- ja loppupiste.
5. Tarkista arvot ja hyväksy oikealla tai peru vasemmalla.

AKK:n säännöissä lisämääräys ja lisäajo-ohje ovat eri ajomääritteitä.
ASkompun yhteinen syöttötapa ei muuta niiden kilpailusääntöjen mukaista
käyttötarkoitusta.

### Tiekatko

1. Paina vaihtopistepainiketta pitkään.
2. Valitse `TIEKATKO`.
3. Valitse korvaavaksi ajoajaksi 11, 21 tai 31 minuuttia.
4. Valitse tiekatkon loppupiste.
5. Hyväksy oikealla tai peru vasemmalla.

ASkompu korvaa valitun alueen laskennan ja tallentaa tapahtuman. Se ei ratkaise,
onko tiekatkon syy hyväksyttävä, eikä täytä kilpailukorttia tai tee
kilpailunjärjestäjälle vaadittavaa ilmoitusta.

## 6. AT

1. Paina AT-painiketta asemalla.
2. Painallushetken kellonaika näkyy väliaikaisesti aikaeron paikalla.
3. Pisteväli, aikaero ja matka jatkavat laskentaa normaalisti.
4. Kun AT-aika on näkyvissä, seuraava AT-painallus vain piilottaa sen. Sitä
   seuraava painallus tallentaa uuden AT-tapahtuman.

## 7. JAT

1. Paina JAT-pisteessä vaihtopistepainiketta lyhyesti.
2. ASkompu jäädyttää tuloajan ja jakson lopullisen aikaeron.
3. Odota tulosnäkymän päättymistä tai ohita se oikealla.
4. Tarkista seuraavan jakson lähtöaika. Muokattavissa JAT-tyypeissä muuta
   minuutteja tarvittaessa.
5. Hyväksy muokattava lähtöaika näytön ja JAT-tyypin osoittamalla painikkeella.
   Yhden leiman EMITin `JAT+AIKA` hyväksyy tarkan tuloajan ja ajomääräyksen
   lisäminuutit automaattisesti ilman erillistä muokkausta tai hyväksyntää.
6. Odota lähtöä. Uusi pisteväli alkaa automaattisesti hyväksyttynä lähtöaikana.

## 8. Maali ja tulokset

1. Paina maalipisteessä vaihtopistepainiketta lyhyesti.
2. Tarkista jäädytetty tuloaika ja kokonaispisteet.
3. Palaa perusnäkymään vasemmalla tai oikealla.
4. Katso tallennetut jaksot ja tapahtumat päävalikon
   `PISTEET JA LOKI` -kohdasta.

## Muista

- Näytön tai taustavalon sammuminen ei pysäytä laskentaa.
- Virran katkeamisen jälkeen prototyyppi palauttaa viimeisen hyväksytyn
  etenemissiirtymän. Sen jälkeisiä pulsseja, trippejä tai koko tapahtumahistoriaa
  ei palauteta.
- Noudata aina liikennesääntöjä, kilpailun sääntöjä ja järjestäjän antamia
  ajomääritteitä.

Tarkemmat käyttökulut ovat sivulla
[Käyttökulut – koottu määrittely](14_Navigointi_ja_kilpailutoiminnot).
