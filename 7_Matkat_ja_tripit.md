# 7. Matkat ja tripit

Sisäiset laskentamatkat ja käyttäjän trip ovat toisistaan riippumattomia. Tripin nollaus ei koskaan muuta aikaeroa tai pisteitä.

## 7.1 Sisäiset matkat

| Arvo | Kooditunniste | Käyttö |
|---|---|---|
| Fyysinen kokonaismatka | `physicalDistance` | tapahtumaloki ja diagnostiikka |
| Jakson kilpailumatka | `stageDistance` | jakson laskenta ja historia |
| Pistevälimatka | `segmentDistance` | aktiivisen SPEED-pistevälin ihanneaika |
| Käyttäjän trip | `tripDistance` | kilpailijan vapaasti nollattava näyttöarvo |

- Matka perustuu matkapulsseihin ja kalibroituun millimetriä/pulssi-arvoon.
- `segmentDistance` nollataan normaalissa vaihtopisteessä.
- Jakson fyysinen nollapiste määräytyy [kilpailutyypin](6_Kilpailutyyppi_EMIT_ja_ei_EMIT) mukaan.
- Peruutussignaalin ollessa aktiivinen pulssi vähentää matkaa.
- Sisäiset arvot säilytetään näyttötarkkuutta paremmalla tarkkuudella.

## 7.2 Trip

- Trip reset ja jalkanollaus nollaavat tripin ilman vahvistusta kaikissa käyttötiloissa.
- Trip ei vaikuta ihanneaikaan, aikaeroon, SPEED-laskentaan tai pisteisiin.
- Paikallisen ulkoisen trip-painikkeen aikana trip pysyy nollassa ja alkaa kertyä vapautuksesta.
- JAT:ssa trip nollataan määritellyn fyysisen nollapisteen mukaisesti. Jos lähtöaikaa ei vielä ole hyväksytty, trip voidaan nollata JAT-painalluksessa ja aina uudelleen varsinaisessa ULA/MLA-lähtöpisteessä.
- Takautuva lähtöajan korjaus ei nollaa tripiä eikä siirrä sen fyysistä nollapistettä.

## 7.3 Tripin näyttö

Trip näytetään kilometreinä neljällä numerolla. Tarkkuusvaihtoehdot ovat `METER`, `TEN_METER` ja `AUTO`; täydellinen formaatti ja automaattirajat määritellään sivulla [Näyttö ja käyttöliittymä](4_Naytto_kilpailutila#43-tripin-näyttötarkkuus).

Näyttötarkkuus ei muuta sisäistä `tripDistance`-arvoa.

## 7.4 Ulkoinen tripnäyttö, vaihe 2

- Ensimmäinen toteutus toimii ilman ulkoista näyttöä.
- Ulkoinen näyttö näyttää vain nelinumeroisen tripin.
- Liitäntä on alle metrin kaapelilla, alustavasti I²C tai SPI.
- CAT6/RJ45 MAY toimia fyysisenä kaapelina, mutta liitäntä ei ole Ethernet ja se merkitään selvästi.
- Näyttö saa virran AS-kompulta eikä sitä kytketä virtojen ollessa päällä.
- Paikallinen kytkin valitsee 1 m / 10 m tarkkuuden.
- Paikallinen nollauspainike ja jalkanollaus ohjaavat samaa trip-nollaustapahtumaa.
- Päivitystaajuus on vakio; tarkka rajapinta ja häiriönsieto ovat backlogissa.

Trip 2 on erillinen myöhempi toiminto. Se ei ole sama asia kuin laskennan sisäinen pistevälimatka.
