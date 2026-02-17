# 10. Mittis ja kalibrointi

Mittis (mittarintarkastusmatka) ilmoitetaan ajomääräyksessä ja syötetään pistevälien syötön seassa “mittis”-valintana.

## Kalibroinnin periaate

- Sisäinen matkamittaus tuottaa mitatun matkan `D_meas` (metreinä) mittiksen aikana.
- Ajomääräys kertoo todellisen matkan `D_ref`.

Kalibrointikerroin päivitys:

- `K_new = K_old * (D_ref / D_meas)`

## Vaikutus

- Päivitys vaikuttaa **vain tulevaan** (ei taannehtivaa korjausta).

## Pysyvä tallennus

Laite tallentaa pysyvästi (vähintään):

- kalibrointikerroin
- pisteytyskertoimet (late/early)
- UI-parametrit (freezeSeconds, longPressDelayMs, repeatRateHz, rullausnopeus)
- (valinnainen) viimeisin kilpailuprofiili

Käynnistyksessä arvot luetaan pysyvästä muistista.
