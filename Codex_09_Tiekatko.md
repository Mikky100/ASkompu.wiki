# Codex Developer Spec – 09 TK-laskenta (tiekatko)

TK on kuljettajan käynnistämä “korvaava ajoaika”, joka ohittaa segmenttejä.

## Alustus

- TK käynnistyy TK-napista.
- TK alkaa edellisen vaihtopisteen alusta (viimeisin “segment start”).

## Tavoite ja eskalointi

- target 11 min (660 s)
- jos target päättyy ja oltaisiin myöhässä → 21 min (1260 s)
- samoin → 31 min (1860 s)

## Ohitetut vaihtopistepainallukset

TK:n aikana POINT-nappi:
- vain kasvattaa `currentSegmentIndex` (kuluttaa segmenttejä)
- ei muuta ihannetta TIME/SPEED-määritelmien mukaan

## Päättyminen

TK-nappi uudelleen vaihtopisteessä:
- TK off
- bannerText = TK11min / TK21min / TK31min 10 s ajan
- normal segment processing jatkuu tästä pisteestä
