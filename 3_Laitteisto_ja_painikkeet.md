# 3. Laitteisto ja painikkeet

Tässä määrittelyssä logiikka erotetaan rautariippumattomaksi (core) ja rautakohtaiseksi (portit), jotta voidaan tukea useita ESP32-variantteja (C5/C6) ja erilaisia näyttöjä.

## Pakolliset painikkeet

- Valikko-/ohjausnapit: **Ylös, Alas, Vasen, Oikea**
- **Vaihtopistenappi**
- **Trip reset** (oma painike; ei pitkää painallusta)
- **Jalkanollaus** (ulkoinen rinnakkaisnappi trip-resetille)

Lisäksi tiekatkoa varten tarvitaan erillinen **TK-nappi** (tai muu selkeä, erillinen ohjaus), koska TK on kilpailutilanteessa kriittinen.

## Pitkät painallukset

Ylös/alas:

- Lyhyt painallus: ±1 askel
- Pitkä painallus:
  - heti alussa tehdään **1 askel** (vastaa lyhyttä painallusta)
  - `longPressDelayMs` jälkeen alkaa toisto yhdellä nopeudella `repeatRateHz`
  - vain **yksi** nopeutustaso (ei useita ramppeja)

`longPressDelayMs` ja `repeatRateHz` ovat asetuksista parametroitavia.

## Backlog (ei toteutusvaatimus tässä versiossa)

- Undo viimeisin vaihtopiste (esim. pitkä painallus vaihtopisenappiin)
- Puuttuvan vaihtopisteen/tuplapainalluksen korjaus
- AT-pisteet (pisteiden tallennus ilman jakson pysäytystä)
- Trip B / ulkoinen toinen trip
