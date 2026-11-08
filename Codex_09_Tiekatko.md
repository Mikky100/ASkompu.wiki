# Codex Developer Spec – 09 Lisämääräys ja tiekatko

Molemmat toteutetaan `SegmentOverride`-oliona. Erillistä TK-painiketta, `TK_ON`-tilaa tai automaattista 11→21→31-eskalointia ei ole.

AKK:n sääntöjen lisämääräys ja lisäajo-ohje käyttävät ASkompussa samaa
`LISÄMÄÄRÄYS`-syöttövirtaa ja samaa `SegmentOverride`-mallia. Käyttöliittymän
yhteinen käsittely ei yhdistä termien virallista kilpailumerkitystä.

## Avaaminen

`POINT LONG_START` avaa UI-valinnan ja merkitsee painalluksen kulutetuksi. Saman painalluksen release ei saa tuottaa `PointReached`-tapahtumaa.

## Validointi

```text
startSegmentIndex >= currentSegmentIndex
endPointIndex > startPointIndex
endPointIndex <= nextJatOrFinishPointIndex
replacementDurationSeconds in 1..3599
```

Lisäksi:

- aktiivisen alueen alku on aktiivisen pistevälin tallennettu alku
- muutos ei saa alkaa aktiivista pistettä edeltävästä historiasta
- TK-kesto kuuluu joukkoon `{660, 1260, 1860}`.

## Hyväksyntä

```text
applyOverride(override):
  preserve original segment definitions in override
  replace selected range with one TIME target
  append override event
  if range is active:
    recalculate from stored start-point snapshot
```

Alkuperäisiä määritelmiä ei hävitetä, jotta muutos voidaan näyttää lokissa ja myöhempi korjaustoiminto voidaan toteuttaa.

## Näyttö

Syöttö näyttää:

- lisämääräyksen ajan muodossa `M:SS`, tai TK-valinnan `11`, `21`, `31`
- alku- ja loppupisteen
- hyväksyntä- ja peruutusohjeet.

Ajonäyttö käyttää hyväksymisen jälkeen normaalia TIME-aikaeroa. Erillistä TK-deltaa tai `TK11min`-jälkibanneria ei nykyisessä määrittelyssä vaadita.
