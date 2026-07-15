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

## Ajomääräysvarasto

Laitteessa on oletuksena enintään yksi nykyinen ajomääräys. Sitä ei tallenneta append-only-arkistoksi.

```
RouteOrderStore.load() -> optional<RouteOrder>
RouteOrderStore.replace(validatedRouteOrder)
RouteOrderStore.clear()
```

- Luonti ja muokkaus tehdään työmuistiin erilliseen luonnokseen. Keskeneräinen luonnos ei muuta nykyistä ajomääräystä.
- Vain kokonaisuutena validoitu ajomääräys korvaa nykyisen ajomääräyksen.
- `replace()` MUST olla loogisesti atominen: sähkökatko tai epäonnistunut kirjoitus ei saa jättää puolikasta ajomääräystä nykyiseksi.
- Ajomääräyksen tallennus erotetaan hitaasti muuttuvista `PersistentSettings`-asetuksista. Toteutus MAY käyttää ajomääräykselle muuttuvan kokoista tallennustapaa.
- Ajomääräyksen korvaaminen ei kasvata pysyvää muistinkäyttöä jokaisella muokkauksella.

## Tuleva tuonti ulkoisesta sovelluksesta

Tallennus ja validointi eivät saa riippua Bluetoothista tai käyttöliittymästä. Tavoiteltu riippuvuussuunta on:

```
Android-sovellus
  -> BluetoothTransport
  -> RouteOrderImportPort
  -> RouteOrderCodec
  -> RouteOrderValidator
  -> RouteOrderStore.replace()
```

- Sama validointi MUST suorittaa sekä laitteella syötetylle että ulkoa tuodulle ajomääräykselle.
- Siirtomuotoa ei lukita vielä JSON-, CBOR- tai binäärimuodoksi.
- Tulevan siirtomuodon MUST sisältää skeemaversio ja pituustieto sekä SHOULD sisältää eheystarkistus.
- Tuotu ajomääräys otetaan käyttöön vasta onnistuneen dekoodauksen, validoinnin ja atomisen korvauksen jälkeen.

## Runtime-palautus

Täydellinen sähkökatkosta palautuminen ei kuulu ensimmäiseen vaiheeseen. Rajapinnan SHOULD kuitenkin erottaa:

- hitaasti muuttuvat pysyvät asetukset
- kilpailuprofiili ja ajomääräys
- tapahtumaloki
- hetkellinen runtime-snapshot.

Runtime-snapshotin rakenne varaa erilliset arvot `trip1DistanceFixed` ja `trip2DistanceFixed`. Trip 2:n palautuminen täydellisestä sähkökatkosta kuuluu samaan myöhempään crash-safe-päätökseen muun runtime-tilan kanssa.

Näin crash-safe snapshot voidaan lisätä muuttamatta core-malleja.

## Tekstivärin tallennus 2026-07-16

`PersistentSettings.textColor` tallennetaan pääkompun asetusvarastoon. Sallittu
arvojoukko on `WHITE`, `RED`, `GREEN`; puuttuva, tuntematon tai vanhan skeeman
arvo palautuu oletukseen `WHITE`. Valinta kirjoitetaan kerran hyväksynnän
yhteydessä eikä renderöinnin aikana.
