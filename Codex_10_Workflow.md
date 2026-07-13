# Codex Developer Spec – 10 Wiki- ja toteutusworkflow

## Määrittelyn muutos

Kun toiminnallinen päätös muuttuu:

1. päivitä yksi aihekohtainen sivu 1–13
2. päivitä sivun 14 käyttökulku vain, jos käyttäjän kokonaiskulku muuttuu
3. päivitä kaikki vaikuttuvat Codex-sivut
4. etsi vanha termi tai arvo koko wikistä
5. tarkista sisäiset linkit
6. lisää tai päivitä toteutuksen testit.

Samaa oletusarvoa ei pidä määritellä usealla toiminnallisella sivulla. Muut sivut linkittävät ensisijaiseen määrittelyyn.

## Wiki ja päärepo

- Wiki on oma repository `ASkompu.wiki`.
- Koodi on repositoryssa `ASkompu`.
- VS Code -workspace MAY sisältää molemmat.
- Julkaisuvaiheen lukittu speksi SHOULD kopioida päärepon `docs/`-hakemistoon tai generoida wikistä versionumerolla, jotta koodi ja sen määrittely voidaan yhdistää samaan julkaisuun.

## Toteutuksen tarkistuslista

- [ ] Core ei riipu GPIO:sta tai näyttöajurista.
- [ ] Kaikilla domain-arvoilla on dokumentoitu yksikkö.
- [ ] Painikkeiden lyhyt/pitkä tapahtuma ei tuota kaksoistoimintoa.
- [ ] Aikaero katkaistaan kohti nollaa ja tasataan UI:ssa oikealle.
- [ ] JAT käyttää painalluksen tapahtuma-aikaa tuloaikana.
- [ ] JAT jäädyttää näkyvän aikaeron ja korostaa pysäytetyn kellon.
- [ ] Tripin näyttötarkkuus ei muuta sisäistä matkaa.
- [ ] Pisteväli näyttää vain määräyksen arvon, ei yksikköä.
- [ ] Lisämääräys/TK voidaan laskea uudelleen historiasta.
- [ ] Pysyvät asetukset validoidaan ja versioidaan.
- [ ] Kaikki tärkeät käyttökulut on katettu automatisoiduilla core-testeillä.
