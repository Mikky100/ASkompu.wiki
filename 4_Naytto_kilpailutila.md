# 4. Näyttö kilpailutilassa

Näyttö jaetaan neljään pääalueeseen (“kvadrantti”), jotka on voitava siirtää parametreilla:

- jokaisella widgetillä on `(x, y, w, h)` prosentteina näytön koosta
- sekä `fontScale`/tyyliparametri

Neljä pääelementtiä:

1. **Kello / aika**
2. **Pistenäyttö (delta sekunteina)**
3. **Trip**
4. **Nykyisen ja tulevan pistevälin tieto** (TIME/SPEED + arvo)

## Freeze JAT/M jälkeen

Kun JAT tai M painetaan:

- laskenta pysähtyy jakson osalta (JAT/M-merkitys)
- näytettävä kellonaika / pääruutu **jäädytetään** `freezeSeconds` ajaksi (oletus 20 s, parametroitavissa)

M-pisteessä pistenäyttöön näytetään `TotalPoints` (kokonaispisteet).
