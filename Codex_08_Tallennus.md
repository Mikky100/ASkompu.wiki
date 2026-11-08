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
- `textColor` tallennetaan arvona `WHITE`, `RED` tai `GREEN`; puuttuva,
  tuntematon tai vanhan skeeman arvo palautuu oletukseen `WHITE`.
- `backlightPercent` tallennetaan avaimella `backlight` 10 prosenttiyksikön
  askelin väliltä 10–100; puuttuva tai virheellinen arvo palautuu oletukseen 60.
- `showWidgetLabels` tallennetaan totuusarvona; puuttuva arvo palautuu oletukseen
  `true`. Nykyinen NVS-avain on `showLabels`.
- `menuFontSize` tallennetaan avaimella `menuFont`; oletus on `MEDIUM`.
- `tripDisplayMode` tallennetaan avaimella `tripDisplay`; oletus on `TRIP_1`.
- `externalResetTarget` ja `internalResetTarget` tallennetaan avaimilla
  `extTripReset` ja `intTripReset`; molempien oletus on `TRIP_1`.
- Pääkompu tallentaa `externalTripSource`-valinnan.
- Ulkoinen näyttö tallentaa paikallisen `ExternalTripPrecision`-asetuksensa omaan asetusvarastoonsa; sitä ei tallenneta pääkompun asetuksiin.

Pakolliset avaimet on lueteltu [datamallissa](Codex_02_Datamallit#persistentsettings).

## Tapahtumavarasto

Ensimmäinen toimiva adapteri on järjestyksen säilyttävä RAM-repository. Se toteuttaa saman portin kuin myöhempi pysyvä varasto, mutta sen sisältö menetetään uudelleenkäynnistyksessä.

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
RouteOrderStore.activity() -> INACTIVE | ACTIVE | COMPLETED
RouteOrderStore.markCompleted()
RouteOrderStore.clear()
```

- Luonti ja muokkaus tehdään työmuistiin erilliseen luonnokseen. Keskeneräinen luonnos ei muuta nykyistä ajomääräystä.
- Vain kokonaisuutena validoitu ajomääräys korvaa nykyisen ajomääräyksen.
- `replace()` MUST olla loogisesti atominen: sähkökatko tai epäonnistunut kirjoitus ei saa jättää puolikasta ajomääräystä nykyiseksi.
- Ajomääräyksen tallennus erotetaan hitaasti muuttuvista `PersistentSettings`-asetuksista. Toteutus MAY käyttää ajomääräykselle muuttuvan kokoista tallennustapaa.
- Ajomääräyksen korvaaminen ei kasvata pysyvää muistinkäyttöä jokaisella muokkauksella.
- Onnistunut `replace()` merkitsee uuden tai korvaavan ajomääräyksen `ACTIVE`-tilaan vasta, kun kokonainen validoitu ajomääräys on tallennettu.
- Maali merkitsee nykyisen ajomääräyksen `COMPLETED`-tilaan. `COMPLETED`-ajomääräystä ei käynnistetä laitteen uudelleenkäynnistyksessä.
- Aktiivisuustieto sidotaan ajomääräyksen tallennussukupolveen tai muuhun yksilöivään versioon. Epäonnistunut korvaus ei saa tehdä vanhasta tai puoliksi tallennetusta ajomääräyksestä aktiivista.
- Aktiivisuustieto on ajomääräyksen elinkaarimetatietoa, ei jatkuvasti muuttuva runtime-snapshot. Sitä ei kirjoiteta jokaisella pulssilla tai tickillä.
- Ennen aktiivisuustiedon käyttöönottoa tallennettu ajomääräys tulkitaan turvallisesti `INACTIVE`-tilaan, ellei sen aktiivisuutta voida osoittaa.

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

ESP32-portti tallentaa etenemissiirtymissä tarkistussummatun runtime-snapshotin
omaan `askompuRun`-nimiavaruuteensa. Snapshot sidotaan ajomääräyksen sisällöstä
johdettuun allekirjoitukseen ja sisältää vähintään kilpailu-/jakso-/pisteväli-
indeksit, hyväksytyn lähtöajan, ihanne- ja matkakertymät, ensimmäisen välin
aktivoinnin, JAT-palautuksen tiedot sekä mahdollisen aktiivisen
`SegmentOverride`-tilan. Kirjoituspyyntö muodostetaan vain
vaihtopisteessä, lähdön aktivoinnissa, JAT-lähtöajan hyväksynnässä tai muussa
laskentaa muuttavassa hyväksynnässä.

Snapshotin skeema tarkistetaan ja sisältö sidotaan ajomääräyksen
allekirjoitukseen. Bootissa snapshot asetetaan corelle ennen aktiivisen
ajomääräyksen aktivointia. Core raportoi portille, hyväksyttiinkö palautus;
ESP32-portti lokittaa löydetyn, tallennetun ja palautetun tilan sarjaporttiin.

Rajapinta erottaa:

- hitaasti muuttuvat pysyvät asetukset
- kilpailuprofiili ja ajomääräys
- tapahtumaloki
- hetkellinen runtime-snapshot.

Kesken olevan pistevälin pulssikohtaista tilaa, trippejä ja koko tapahtumalokia
ei kirjoiteta jatkuvasti flashiin; niiden täydellinen crash-safe palautus on
erillinen jatkokehitys.

Näin crash-safe snapshot voidaan lisätä muuttamatta core-malleja.
