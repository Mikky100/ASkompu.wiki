# 10. Mittis, kalibrointi ja pysyvät asetukset

## 10.1 Mittis

Mittis eli mittarintarkastusmatka määritellään ajomääräyksessä metreinä. Se syötetään pistevälien yhteydessä `MITTIS`-tyyppinä.

MITTIS-pistevälin alussa Trip 1 nollataan. Näytöllä Trip 1 pidetään nollassa 10 sekuntia, mutta sisäinen Trip 1:n ja kilpailumatkan laskenta jatkuu heti nollasta. Pitoajan jälkeen näytetään sillä välin kertynyt nykyinen Trip 1 -arvo.

- `D_meas`: kalibroidulla nykyarvolla mitattu matka mittiksen aikana
- `D_ref`: ajomääräyksen ilmoittama todellinen matka.

```text
K_new = K_old × (D_ref / D_meas)
```

Ensimmäinen toteutus laskee saman positiivisilla kokonaisluvuilla millimetreissä:

```text
K_new = trunc(K_old × D_ref_mm / D_meas_mm)
```

Jako katkaistaan alaspäin kohti nollaa eikä välitulosta kerätä liukulukuna. Nolla tai negatiivinen `D_meas_mm` ei tuota hyväksyttävää kerroinehdotusta.

MITTIS on yksi täsmällinen pisteväli. Ajomääräys sisältää samalle välille
referenssimatkan `D_ref` ja ajoajan.

- Mittaus alkaa pistevälin alkupainalluksesta ja päättyy saman pistevälin
  loppupainallukseen.
- `D_meas` on täsmälleen näiden painallusten välillä nykyisellä kertoimella
  laskettu todellinen ajomatka.
- Pistevälin päättyessä kompu näyttää nykyisen ja ehdotetun kertoimen,
  esimerkiksi `1252 -> 1248`.
- Oletusvalinta on `VAIHDA`. Oikea hyväksyy uuden kertoimen ja vasen hylkää
  ehdotuksen.
- Kilpailunaikainen tilakone ja painallustapahtumiin kytkentä toteutetaan
  kilpailukulun yhteydessä; ajomääräysmalli ja syöttö sisältävät tiedot valmiiksi.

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
| Näyttö | `displayProfile`, `textColor`, `backlightPercent`, `showWidgetLabels`, `menuFontSize`, `timeDeltaFormat`, `jatResultSeconds`, `atDisplayDistanceM` |
| Tripit | `tripDisplayMode`, `externalResetTarget`, `internalResetTarget` |
| Kilpailu | viimeisin kilpailutyyppi ja MAY viimeisin ajomääräysprofiili |

Kaikilla asetuksilla MUST olla validoitu oletusarvo. Tallennuksessa käytetään skeemaversiota, jotta vanhat asetukset voidaan migroida tai palauttaa turvallisesti oletuksiin.

## 10.4 Kirjoituspolitiikka

- Pysyvään muistiin kirjoitetaan vain arvon muuttuessa.
- Valikkoarvo kirjoitetaan hyväksynnässä tai hallitusti valikosta poistuttaessa.
- Tiheästi muuttuvaa runtime-dataa ei kirjoiteta jokaisella tickillä.
- Virheellinen tai tuntematon arvo korvataan oletuksella ja kirjataan diagnostiikkaan.
