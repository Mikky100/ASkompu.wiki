# 7. Matkat ja tripit

Sisäiset laskentamatkat ja käyttäjän tripit ovat toisistaan riippumattomia. Tripin nollaus ei koskaan muuta aikaeroa tai pisteitä.

## 7.1 Sisäiset matkat

| Arvo | Kooditunniste | Käyttö |
|---|---|---|
| Fyysinen kokonaismatka | `physicalDistance` | tapahtumaloki ja diagnostiikka |
| Jakson kilpailumatka | `stageDistance` | jakson laskenta ja historia |
| Pistevälimatka | `segmentDistance` | aktiivisen SPEED-pistevälin ihanneaika |
| Trip 1 | `trip1Distance` | ensisijainen vapaasti nollattava käyttäjätrip |
| Trip 2 | `trip2Distance` | Trip 1:stä riippumaton vapaasti nollattava käyttäjätrip |

- Matka perustuu matkapulsseihin ja kalibroituun millimetriä/pulssi-arvoon.
- `segmentDistance` nollataan normaalissa vaihtopisteessä.
- Jakson fyysinen nollapiste määräytyy [kilpailutyypin](6_Kilpailutyyppi_EMIT_ja_ei_EMIT) mukaan.
- Peruutussignaalin ollessa aktiivinen pulssi vähentää kaikkia kertyviä matkoja.
- Sisäiset arvot säilytetään näyttötarkkuutta paremmalla tarkkuudella.

## 7.2 Trip 1

- Trip 1 on nykyinen pääasiallinen käyttäjätrip.
- Trip 1 -painike, jalkanollaus ja ulkoisen näytön `RESET(TRIP_1)` nollaavat Trip 1:n ilman vahvistusta kaikissa käyttötiloissa.
- Paikallisen painettuna pidettävän Trip 1 -painikkeen aikana Trip 1 pysyy nollassa ja alkaa kertyä vapautuksesta.
- Jokainen JAT-painallus nollaa Trip 1:n automaattisesti. `EMIT_MLA`- ja `EMIT_ULA`-kuluissa Trip 1 nollataan aina uudelleen varsinaisessa MLA/ULA-lähtöpisteessä, kun lähtöaika hyväksytään. `MANNED_JAT`- ja `EMIT_JAT_OFFSET`-kuluissa toista automaattinollausta ei tehdä.
- Takautuva lähtöajan korjaus ei nollaa Trip 1:tä eikä siirrä sen fyysistä nollapistettä.
- Trip 1 ei vaikuta ihanneaikaan, aikaeroon, SPEED-laskentaan tai pisteisiin.

## 7.3 Trip 2

- Trip 2 kertyy samasta kalibroidusta, allekirjoitetusta matkan muutoksesta kuin Trip 1.
- Trip 2 käyttää omaa erillistä fyysistä nollauspainiketta.
- Trip 2 -painike ja ulkoisen näytön `RESET(TRIP_2)` nollaavat vain Trip 2:n ilman vahvistusta.
- Trip 1:n nollaus, jalkanollaus, vaihtopiste, lähtö, maali, JAT-painallus, JAT-tulo, JAT-lähtö tai muu JAT-automaatio MUST NOT nollata, jäädyttää tai muuten muuttaa Trip 2:ta.
- Trip 2 ei vaikuta kilpailulaskentaan, aikaeroon, pisteytykseen, vaihtopistehistoriaan tai Trip 1:een.
- Trip 2 MUST voida näyttää vähintään yhdessä pääkompun näkymässä.
- Trip 2 MAY valita ulkoisen tripnäytön lähteeksi. Tämä ei ole ensimmäisen ulkoisen näyttötoteutuksen hyväksymisvaatimus.

## 7.4 Pääkompun tripnäyttö

Pääkompun Trip 1 näytetään kilometreinä neljällä numerolla. Tarkkuusvaihtoehdot ovat `METER`, `TEN_METER` ja `AUTO`; täydellinen formaatti ja automaattirajat määritellään sivulla [Näyttö ja käyttöliittymä](4_Naytto_kilpailutila#43-tripin-näyttötarkkuus). Näyttötarkkuus ei muuta sisäistä arvoa.

Trip 2:n pääkompun näyttötapa käyttää samaa formatointia, mutta sen näkymävalinta ja nollaus ovat Trip 1:stä erillisiä.

## 7.5 Ulkoinen tripnäyttö

- Ulkoinen näyttö on pääkompun alisteinen näyttö- ja syöttölaite. Pääkompu omistaa molemmat triparvot ja käsittelee nollaukset.
- Yksi ulkoinen näyttö näyttää kerrallaan joko `TRIP_1`- tai `TRIP_2`-lähdettä. Oletus on `TRIP_1`.
- Ulkoisen näytön paikallinen tarkkuus on `ONE_METER` tai `TEN_METERS`. Asetus kuuluu ulkoiselle laitteelle ja säilytetään sen omassa pysyvässä muistissa.
- Ulkoisen näytön tarkkuus ei muuta pääkompun triptarkkuutta, sisäistä matkaa, kalibrointia tai kilpailulaskentaa.
- LilyGOn omilla painikkeilla tarkkuutta MAY muuttaa vain testi-, debug- tai huoltotilassa, ei auton koeajossa.
- Ulkoinen nollauspainike lähettää pääkompulle lähteen sisältävän yksilöidyn nollauspyynnön. Ulkoinen näyttö näyttää nollan vasta pääkompun vahvistetusta tilapäivityksestä.
- Jos yhteys katkeaa, ulkoinen näyttö näyttää viimeisen kelvollisen arvon vanhentuneena eikä lähetä nollausta automaattisesti uudelleen.
- Pääkompu lähettää kokonaisen nykytilan toistuvasti; vioittunut tai puutteellinen viesti hylätään tarkistussumman perusteella.
