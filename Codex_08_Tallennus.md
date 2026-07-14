# Codex Developer Spec – 08 Tallennus

## Asetusvarasto

```text
SettingsRepository.load() -> PersistentSettings
SettingsRepository.save(changedFields)
```

- `schemaVersion` on pakollinen.
- Lataus validoi kaikki kentät.
- Virheellinen kenttä palautetaan oletukseen rikkomatta muita kelvollisia kenttiä.
- Kirjoita vain muuttuneet arvot.
- UI tekee yhden hallitun kirjoituksen hyväksynnässä tai valikosta poistuttaessa.
- Pääkompu tallentaa `externalTripSource`-valinnan.
- Ulkoinen näyttö tallentaa paikallisen `ExternalTripPrecision`-asetuksensa omaan asetusvarastoonsa; sitä ei tallenneta pääkompun asetuksiin.

Pakolliset avaimet on lueteltu [datamallissa](Codex_02_Datamallit#persistentsettings).

## Tapahtumavarasto

```text
EventRepository.append(EventRecord)
EventRepository.markCancelled(eventId)
EventRepository.readFrom(eventId | clockTime)
```

- Tapahtumat ovat append-only; peruminen merkitään eikä alkuperäistä riviä tarvitse poistaa.
- JAT- ja maalioperaation `EventRecord` ja `StageResult` pitää tallentaa yhtenä loogisena transaktiona.
- Takautuva uudelleenlaskenta saa lukea historiaa mutta ei hiljaisesti muuttaa alkuperäisiä havaintoja.

## Runtime-palautus

Täydellinen sähkökatkosta palautuminen ei kuulu ensimmäiseen vaiheeseen. Rajapinnan SHOULD kuitenkin erottaa:

- hitaasti muuttuvat pysyvät asetukset
- kilpailuprofiili ja ajomääräys
- tapahtumaloki
- hetkellinen runtime-snapshot.

Runtime-snapshotin rakenne varaa erilliset arvot `trip1DistanceFixed` ja `trip2DistanceFixed`. Trip 2:n palautuminen täydellisestä sähkökatkosta kuuluu samaan myöhempään crash-safe-päätökseen muun runtime-tilan kanssa.

Näin crash-safe snapshot voidaan lisätä muuttamatta core-malleja.
