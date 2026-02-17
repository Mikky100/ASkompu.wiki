# Codex Developer Spec – 08 Pysyvä tallennus

Tallennettavat avaimet:

- `calibrationK`
- `lateFactor`, `earlyFactor`
- `freezeSeconds`
- `longPressDelayMs`, `repeatRateHz`
- (valinnainen) viimeisin kilpailuprofiili (segmenttilista)

Kirjoituspolitiikka:
- kirjoita vain kun arvo muuttuu
- (toteutus) debounce / “apply” hetki valikosta poistuttaessa
