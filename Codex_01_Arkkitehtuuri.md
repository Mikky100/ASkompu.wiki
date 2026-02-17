# Codex Developer Spec – 01 Arkkitehtuurimalli

## Periaate: Core + Ports

- `core/` sisältää kaiken kilpailulogiikan, laskennan ja tilakoneet.
- `ports/<portti>/` sisältää rautariippuvat osat:
  - HAL (napit, pulssit, aika, NVS/Preferences, jne.)
  - Display-ajurit (ST7789/ILI9xxx/OLED/…)
  - UI-renderöinti (layout-profiili + view model)

Core EI:
- lue GPIO:ta
- piirrä näyttöä
- käytä keskeytyksiä suoraan
- tallenna NVS:ään suoraan

Core Kyllä:
- vastaanottaa tapahtumia (Events)
- päivittää tilaa (State)
- tuottaa “view modelin” (DisplayModel)

## Event loop -malli

Portti kerää tapahtumat:
- pulssit (matkainkrementti)
- nappitapahtumat (press/release/long)
- ajan eteneminen (tick)
- mahdolliset ulkoiset resetit (jalkanollaus)

Portti kutsuu corea:
- `core.step(events, now)` → palauttaa uuden tilan ja view modelin.
