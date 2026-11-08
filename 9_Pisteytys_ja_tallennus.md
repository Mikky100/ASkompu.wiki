# 9. Pisteytys ja tapahtumaloki

## 9.1 Pisteytys

Pisteet lasketaan JAT:ssa ja maalissa pysäytetystä aikaerosta.

```text
deltaSeconds = trunc(delta_ms / 1000)
lateSeconds  = max(0, −deltaSeconds)
earlySeconds = max(0,  deltaSeconds)
points       = lateSeconds × lateFactor + earlySeconds × earlyFactor
```

Oletukset:

- `lateFactor = 1`
- `earlyFactor = 3`.

Jokaisesta päättyneestä jaksosta tallennetaan `StageResult`. Kokonaispisteet ovat tallennettujen jaksojen pisteiden summa. AT-tapahtuma ei nykyisessä määrittelyssä muodosta virhepisteitä eikä päätä jaksoa.

## 9.2 Tapahtumatyypit

Lokiin tallennetaan vähintään:

- normaali vaihtopiste ja sen mahdollinen peruminen
- AT
- JAT
- maali
- lähtöajan ehdotus, hyväksyntä ja korjaus
- lisämääräys
- tiekatko
- peruutussignaalin muutos
- trip-nollaus SHOULD tallentaa ainakin ajan ja matkan.

## 9.3 Yhteinen tapahtumatietue

Kenttä tallennetaan, kun se soveltuu tapahtumaan:

| Kenttä | Kuvaus |
|---|---|
| `eventId` | monotonisesti kasvava tunniste |
| `eventType` | tapahtuman enum |
| `clockTime` | kellonaika sekunnin tarkkuudella |
| `competitionTimeMs` | kilpailuaika |
| `stageIndex` | jakson numero |
| `segmentIndex` | pistevälin numero |
| `segmentDefinitionBefore/After` | vanha ja uusi määräys |
| `physicalDistance` | fyysinen kokonaismatka |
| `stageDistance` | jakson matka |
| `segmentDistance` | pistevälimatka |
| `tripDistance` | käyttäjän trip |
| `speedKmh` | tapahtumahetken nopeus |
| `tIdealMs` | kumulatiivinen ihanneaika |
| `deltaMs` | tapahtumahetken aikaero |
| `reverseActive` | peruutussignaalin tila |
| `proposal/originalValue/newValue` | muokkausten arvot |
| `cancelled` | peruttiinko tapahtuma |

JAT-tapahtumassa `clockTime` on tuloaika ja `deltaMs` lopullinen pysäytetty aikaero. Ihanneaikaa ei tarvitse näyttää käyttöliittymässä, vaikka se tallennetaan laskennan jäljitettävyyttä varten.

## 9.4 Tallennusperiaate

- Ensimmäinen toimiva tapahtumavarasto on järjestyksen säilyttävä RAM-repository. Tapahtumat ja `StageResult`-arvot ovat käytettävissä tulos- ja tapahtumavalikoissa laitteen käynnissäolon ajan.
- Tapahtumat säilytetään järjestyksessä eikä hyväksyttyä historiaa kirjoiteta hiljaisesti uudelleen.
- Peruttu tapahtuma merkitään perutuksi; se voidaan säilyttää auditointia varten.
- Pisteytyksen pitää olla uudelleen laskettavissa tallennetusta `StageResult`- ja tapahtumadatasta.
- Vaihtopisteissä ja muissa olennaisissa etenemissiirtymissä tallennetaan
  tarkistussummattu runtime-snapshot NVS:ään. Se sisältää ajomääräyksen
  allekirjoituksen, kilpailu- ja jaksoindeksit, hyväksytyn lähtöajan,
  laskentakertymät sekä JAT-odotuksen tiedot. Pulssit tai loop eivät kirjoita
  flashia. Aktiivisen lisämääräyksen tai tiekatkon laskentatila kuuluu
  snapshotiin. Snapshot tyhjennetään maalissa ja uuden ajomääräyksen yhteydessä.
- Täydellinen pysyvä tapahtumahistoria ja kesken olevan pistevälin jokaisen
  pulssin crash-safe säilytys eivät vielä kuulu tähän snapshotiin.
