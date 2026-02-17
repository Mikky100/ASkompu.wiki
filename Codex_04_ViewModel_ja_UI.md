# Codex Developer Spec – 04 View model ja UI

## DisplayModel (core → portti)

Core palauttaa “mitä näytetään”, portti päättää “miten piirretään”.

Suositeltu sisältö:

- `clockText` (kello)
- `deltaText` (esim. +123 / -45)
- `tripText` (kilpailijan trip)
- `segmentNowText` (nykyinen väli: TIME 02:30 / SPEED 60)
- `segmentNextText` (seuraava väli)
- `bannerText` (esim. TK11min, JAT, M, FREEZE)
- `freezeActive` (bool)

## LayoutProfile (porttikohtainen)

- neljän alueen `(x,y,w,h)` prosentit
- fonttiskaalat
- mahdolliset supistetut layoutit (OLED)
