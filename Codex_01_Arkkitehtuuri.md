# Codex Developer Spec – 01 Arkkitehtuuri

## Core + ports

```text
physical inputs ──> port/HAL ──> InputEvent[] ──> core.step()
                                                   │
                         persistence requests <────┼────> RuntimeState
                                                   │
display driver <── UI renderer <── DisplayModel <──┘
```

## Hakemistorakenne

```text
core/
  model/          enums and value objects
  state/          competition and UI state machines
  calculation/    TIME, SPEED, scoring and recalculation
  events/         typed input and domain events
  display/        semantic DisplayModel builder
  persistence/    storage interfaces and schemas

ports/
  jc4827w543n/
  esp32s3_spi480x320/
  lilygo_tdisplay_s3/
```

## Core ei saa

- lukea GPIO:ta tai keskeytysrekistereitä
- käyttää näyttöajuria tai pikselikoordinaatteja
- käyttää NVS/Preferences-rajapintaa suoraan
- päätellä painikkeen pitkää painallusta raakatilasta
- käyttää liukulukua silloin, kun fixed-point takaa deterministisemmän laskennan.

## Core vastaa

- kilpailun ja UI:n tilakoneista
- aika- ja matkalaskennasta
- ajomääräyksen validoinnista
- tapahtumahistoriasta ja takautuvasta uudelleenlaskennasta
- pisteytyksestä
- semanttisesta `DisplayModel`-oliosta
- pysyvien kirjoituspyyntöjen muodostamisesta.

## Portti vastaa

- kellosta ja monotonisesta ajasta
- painike-, pulssi- ja peruutussignaalien lukemisesta
- debouncesta, lyhyen/pitkän painalluksen tunnistamisesta ja repeat-tapahtumista
- näytön layoutista, fonteista, kirkkaudesta ja osittaispäivityksistä
- pysyvän muistin toteutuksesta
- lokien viennistä ja diagnostiikasta.

## Event loop

```text
StepResult core.step(
  span<const InputEvent> events,
  ClockTime nowClock,
  MonotonicTime nowMono
)
```

`StepResult` sisältää uuden `DisplayModel`-olion, domain-tapahtumat ja mahdolliset pysyvät kirjoituspyynnöt. Sama syötejono ja sama alkutila MUST tuottaa saman domain-tilan.
