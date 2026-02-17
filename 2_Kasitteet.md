# 2. Käsitteet

## Vaihtopiste
Piste, jossa kilpailija painaa **vaihtopistenappia**.

- Vaihtopisteet on numeroitu juoksevasti koko kilpailun läpi: 1,2,3…  
- Myös JAT-pisteet ovat vaihtopisteitä samalla numeroinnilla.
- Maali **M** on viimeinen vaihtopiste, jossa kilpailija painaa vaihtopistenappia, jotta viimeisen pistevälin virhepisteet saadaan talteen.

**Lähtö (L)** on erityistapaus: L:ssä **ei paineta** vaihtopistenappia.

## Pisteväli
Kahden peräkkäisen vaihtopisteen välinen osuus.

Pistevälille annetaan joko:
- **TIME**: ajoaika minuutteina ja sekunteina (mm:ss)
- **SPEED**: keskinopeus tasalukuna km/h
- **MITTIS**: mittarintarkastusmatka metreinä, jolla päivitetään kalibrointi (vaikuttaa vain tulevaan)

## Jakso
Kilpailu koostuu jaksoista (1–20 kpl).

- Jakso alkaa lähdöstä tai JAT:n jälkeen.
- Jakso päättyy JAT-vaihtopisteeseen (jakso-aikatarkastus) tai kilpailun lopussa M:ään.
- Jakson sisällä poikkeama ihanteeseen on **kumulatiivinen** (ei nollaudu pisteväleittäin).

## Delta (pistenäyttö)
Pistenäyttö näyttää aina erotuksen sekunteina:

- `delta > 0` = ennakkoa / “varaa” (näytetään +sek)
- `delta < 0` = myöhää (näytetään −sek)

Delta on aina jakson kumulatiivinen erotus.

## ULA, ULA+2min, AUTO+2min
JAT:n jälkeen seuraava jakso alkaa yhdellä seuraavista:

- **ULA**: käyttäjä syöttää seuraavan jakson lähtöajan.
- **ULA+2min**: käyttäjä syöttää lähtöajan, ja ihanne sisältää +2 min hyvityksen.
- **AUTO+2min**: (EMIT-tyypillinen) +2 min hyvitys ilman erillistä lähtöajan syöttöä.

## Tiekatko (TK)
Kuljettajan käynnistettävä tila, joka korvaa yhden tai useamman pistevälin yhdellä korvaavalla ajoajalla:

- TK-tavoite eskaloituu tarvittaessa: 11 → 21 → 31 min.
- TK:n aikana vaihto­piste­painallukset “ohitetaan” (ne vain kuluttavat välejä, eivät muuta laskentaa).
