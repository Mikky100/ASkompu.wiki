# 10. Mittis, kalibrointi ja pysyvät asetukset

## 10.1 Mittis

Mittis eli mittarintarkastusmatka määritellään ajomääräyksessä metreinä. Se syötetään pistevälien yhteydessä `MITTIS`-tyyppinä.

- `D_meas`: kalibroidulla nykyarvolla mitattu matka mittiksen aikana
- `D_ref`: ajomääräyksen ilmoittama todellinen matka.

```text
K_new = K_old × (D_ref / D_meas)
```

Päivitys vaikuttaa vain tuleviin matkapulsseihin. Aiemmin tallennettuja matkoja, tapahtumia, aikaeroja tai pisteitä ei muuteta.

## 10.2 Mittarikerroin

Käyttäjälle mittarikerroin esitetään millimetreinä per pulssi:

```text
1000 = 1000 mm/pulssi = 1 m/pulssi
```

Tiheä ABS-signaali voi vaatia desimaalitarkkuutta. Sisäinen arvo SHOULD tallentaa fixed-point-muodossa, esimerkiksi sadasosamillimetreinä per pulssi. Ulkoista pulssinpuolittajaa ei oleteta, mutta anturin sähköinen sovitus on porttikohtainen.

## 10.3 Pysyvät asetukset

| Ryhmä | Avaimet |
|---|---|
| Kalibrointi | `mmPerPulseFixed` |
| Pisteytys | `lateFactor`, `earlyFactor` |
| Painikkeet | `longPressDelayMs`, `repeatRateHz`, `pointLongPressMs`, `debounceMs` |
| Näyttö | `displayProfile`, `showWidgetLabels`, `timeDeltaFormat`, `jatResultSeconds`, `atDisplayDistanceM` |
| Trip-näyttö | `tripDisplayMode`, `tripAutoLowKmh`, `tripAutoHighKmh`, `tripAutoDwellMs` |
| Kilpailu | viimeisin kilpailutyyppi ja MAY viimeisin ajomääräysprofiili |

Kaikilla asetuksilla MUST olla validoitu oletusarvo. Tallennuksessa käytetään skeemaversiota, jotta vanhat asetukset voidaan migroida tai palauttaa turvallisesti oletuksiin.

## 10.4 Kirjoituspolitiikka

- Pysyvään muistiin kirjoitetaan vain arvon muuttuessa.
- Valikkoarvo kirjoitetaan hyväksynnässä tai hallitusti valikosta poistuttaessa.
- Tiheästi muuttuvaa runtime-dataa ei kirjoiteta jokaisella tickillä.
- Virheellinen tai tuntematon arvo korvataan oletuksella ja kirjataan diagnostiikkaan.

## 10.5 MITTIS-pistevälin kilpailunaikainen kalibrointi (tarkennus 2026-07-16)

MITTIS on yksi täsmällinen pisteväli, ei kahden peräkkäisen segmentin yhdistelmä.
Ajomääräys sisältää samalle välille referenssimatkan `D_ref` ja ajoajan.

- Mittaus alkaa pistevälin alkupainalluksesta.
- Mittaus päättyy saman pistevälin loppupainallukseen.
- `D_meas` on täsmälleen näiden painallusten välillä nykyisellä kertoimella
  laskettu todellinen ajomatka.
- Pistevälin päättyessä lasketaan `K_new = K_old × (D_ref / D_meas)`.
- Kompu näyttää nykyisen ja ehdotetun kertoimen, esimerkiksi `1252 -> 1248`.
- Oletusvalinta on `VAIHDA`. Oikea hyväksyy uuden kertoimen ja vasen hylkää
  ehdotuksen.
- Hyväksytty kerroin vaikuttaa vain tuleviin pulsseihin. Aiemmin tallennettuja
  matkoja tai kilpailutapahtumia ei lasketa uudelleen.

Tämän kilpailunaikainen tilakone ja painallustapahtumiin kytkentä toteutetaan
kilpailukulun yhteydessä; ajomääräysmalli ja syöttö varaavat tiedot valmiiksi.
