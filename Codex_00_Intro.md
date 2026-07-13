# Codex Developer Spec – 00 Johdanto

Tämä osio muuntaa toiminnallisen määrittelyn toteutussopimuksiksi. Se on tarkoitettu sekä ihmiskehittäjälle että koodia tuottavalle työkalulle.

## Lähteiden etusija

1. Aihekohtaiset toiminnalliset sivut 1–13.
2. [Käyttökulut](14_Navigointi_ja_kilpailutoiminnot) kokonaisuuden ymmärtämiseen.
3. Codex Developer Spec toteutusrakenteeseen.
4. Toteutuskoodi.

Jos alempi taso on ristiriidassa ylemmän kanssa, ylempi voittaa ja alempi pitää korjata samassa muutoksessa.

## Toteutuksen pääsopimukset

- Kilpailulogiikka on rautariippumattomassa `core/`-kerroksessa.
- Portti muuntaa fyysiset syötteet tyypitetyiksi tapahtumiksi.
- Core käsittelee tapahtumat deterministisesti tapahtuma-ajan järjestyksessä.
- Core tuottaa semanttisen `DisplayModel`-olion; portti vastaa pikseleistä ja fonteista.
- Näyttöformaatti ei muuta laskennan sisäistä tarkkuutta.
- Kaikki hyväksytyt kilpailutapahtumat ovat jäljitettävissä tapahtumalokista.
- Pysyvät asetukset validoidaan ja versioidaan.

## Sivut

1. [Arkkitehtuuri](Codex_01_Arkkitehtuuri)
2. [Datamallit](Codex_02_Datamallit)
3. [Tilakoneet](Codex_03_Tilakoneet)
4. [ViewModel ja UI](Codex_04_ViewModel_ja_UI)
5. [Tapahtumat ja syötteet](Codex_05_Tapahtumat_ja_Syotteet)
6. [Laskenta](Codex_06_Laskenta)
7. [Pisteytys](Codex_07_Pisteytys)
8. [Tallennus](Codex_08_Tallennus)
9. [Lisämääräys ja tiekatko](Codex_09_Tiekatko)
10. [Workflow](Codex_10_Workflow)
