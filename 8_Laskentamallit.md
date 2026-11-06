# 8. Laskentamallit

## 8.1 Yhteiset suureet

| Suure | Merkitys | Yksikkö |
|---|---|---|
| `t_real_ms` | jakson toteutunut aika | ms |
| `t_ideal_ms` | jakson kumulatiivinen ihanneaika | ms |
| `delta_ms` | ihanneaika − toteutunut aika | ms |
| `deltaSeconds` | näytettävä ja pisteytettävä kokonaissekunti | s |

```text
delta_ms = t_ideal_ms − t_real_ms
deltaSeconds = trunc(delta_ms / 1000)
```

Katkaisu tehdään kohti nollaa; arvoa ei pyöristetä.

## 8.2 TIME-pisteväli

TIME-määräys antaa pistevälin keston `T_seconds`.

```text
t_ideal_at_segment_end = t_ideal_before_segment + T_seconds
```

Jakson aikaero pysyy kumulatiivisena. Pistevälin alussa TIME-osuus antaa jäljellä olevan ajan ennakkona ja ihanteellisessa vaihtopisteessä sen osuus on kulunut nollaan.

Näytöllä pistevälin aika esitetään ilman minuutin etunollaa, esimerkiksi `3:40`. Syöttö ja sisäinen arvo validoidaan välillä 1–3599 sekuntia.

## 8.3 SPEED-pisteväli

SPEED-määräys antaa tasalukuisen keskinopeuden `V_kmh`.

```text
t_ideal_segment_s = segmentDistance_m × 3.6 / V_kmh
t_ideal_ms = t_ideal_before_segment_ms + t_ideal_segment_s × 1000
delta_ms = t_ideal_ms − t_real_ms
```

`segmentDistance_m` on laskennan sisäinen matka eikä käyttäjän trip.

## 8.4 Lähtöaika ja odotus

Kun lähtöaika hyväksytään, seuraavan jakson aikaero muodostetaan suhteessa hyväksyttyyn aikaan:

- ennen lähtöaikaa aikaero on positiivinen ja vähenee ajan edetessä
- menneisyyteen hyväksytty aika tuottaa välittömästi negatiivisen aikaeron
- takautuva muutos laskee ajan ja keskinopeusvertailun uudelleen tallennetusta historiasta
- matkan fyysinen nollapiste ei siirry takautuvan aikakorjauksen mukana.

EMIT-ULA/MLA-tapauksessa JAT-alueen pulssit eivät kerrytä uuden jakson `segmentDistance`-arvoa ennen fyysistä lähtöpistettä.

## 8.5 Lisämääräys ja tiekatko

Lisämääräys tai TK korvaa valitun pistevälialueen alkuperäiset TIME/SPEED-määräykset yhdellä TIME-määräyksellä. Aktiivinen alue lasketaan uudelleen tallennetusta alkupisteen ajasta ja matkasta. Katso [Lisämääräys ja tiekatko](12_Tiekatko_TK).

## 8.6 JAT+ULA/MLA-odotuksen ihanneaika

Ennen hyväksyttyä ULA/MLA-lähtöhetkeä uuden pistevälin osuus on nolla:
`deltaMs = -tRealMs`. Lähtöhetkellä mukaan otetaan aktiivisen pistevälin
normaali TIME/MITTIS/SPEED-osuus. TIME 300 s alkaa lähtöajasta, ei
JAT-saapumisesta. Alkukilpailun ja muiden JAT-tyyppien toiminta säilyy.
