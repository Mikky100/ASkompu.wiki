# 2. Käsitteet

Tällä sivulla määritellyt termit ja kooditunnisteet ovat voimassa koko wikissä.

## Kilpailun rakenne

| Termi | Kooditunniste | Määritelmä |
|---|---|---|
| Lähtö | `START_L` | Kilpailun tai jakson lähtö. Lähdössä ei paineta vaihtopistenappia. |
| Vaihtopiste | `NORMAL` | Piste, jossa vaihtopistenapin lyhyt vapautus päättää nykyisen pistevälin ja aktivoi seuraavan. |
| Pisteväli | `SegmentDefinition` | Kahden peräkkäisen pisteen välinen ajo-osuus. |
| Jakso | `Stage` | Lähdöstä tai JAT-alueen jälkeisestä lähtöpisteestä seuraavaan JAT:iin tai maaliin ulottuva kokonaisuus. |
| AT | `AT` | Aikatarkastus, joka tallentaa tapahtuman mutta ei katkaise pisteväliä tai jaksoa. |
| JAT | `JAT` | Jakso-aikatarkastus, joka päättää jakson ja käynnistää seuraavan jakson lähtölogiikan. |
| Maali | `FINISH_M` | Viimeinen vaihtopiste, joka päättää kilpailun. |

Vaihtopisteet numeroidaan juoksevasti koko kilpailun läpi. Myös JAT ja maali kuuluvat samaan pistejärjestykseen.

## Pistevälin määräys

| Tyyppi | Kooditunniste | Arvo | Ajonäytön esimerkki |
|---|---|---:|---|
| Ajoaika | `TIME` | 1–3599 s | `5-6 3:40` |
| Keskinopeus | `SPEED` | tasaluku km/h | `5-6 42` |
| Mittarintarkastusmatka | `MITTIS` | metrejä | vain syöttö- ja tulosnäkymissä |

Pistevälin ajonäytössä kaksoispiste erottaa ajan nopeudesta. Yksikköä tai tyyppiselitettä ei normaalisti näytetä.

## Aikaero

**Aikaero** on jakson kumulatiivinen erotus:

```text
aikaero = ihanneaika − toteutunut aika
```

- `aikaero > 0`: ennakossa, näytetään plusmerkkisenä
- `aikaero < 0`: myöhässä, näytetään miinusmerkkisenä
- `aikaero = 0`: ihanneajassa

Koodissa käytetään nimiä `delta_ms` ja `deltaSeconds`. Käyttöliittymän nimi on `AIKAERO`; termiä *pistenäyttö* ei käytetä uutena tunnisteena, koska se sekoittuu virhepisteisiin.

## JAT-alueen lähtötyypit

| Tyyppi | Kooditunniste | Periaate |
|---|---|---|
| Miehitetty JAT | `MANNED_JAT` | Käyttäjä muokkaa asemalta saatua lähtöaikaa. |
| EMIT-JAT + lisäaika | `EMIT_JAT_OFFSET` | Kompu hyväksyy automaattisesti tarkan JAT-tuloajan plus ajomääräyksen lisäajan. |
| EMIT-JAT + EMIT-MLA | `EMIT_MLA` | Aika hyväksytään erillisellä MLA-pisteellä. |
| EMIT-JAT + EMIT-ULA | `EMIT_ULA` | Aika hyväksytään erillisellä ULA-pisteellä. |

## Lisämääräys ja tiekatko

- **Lisämääräys** korvaa valitun pistevälin tai pistevälialueen annetulla ajoajalla.
- **Tiekatko** (`TK`) korvaa aktiivisen pistevälin alusta valittuun loppupisteeseen ulottuvan alueen 11, 21 tai 31 minuutin ajoajalla.

Tarkka kulku on sivulla [Lisämääräys ja tiekatko](12_Tiekatko_TK).
