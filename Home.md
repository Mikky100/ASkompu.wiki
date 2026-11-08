# AS-kompu Wiki

AS-kompu on suomalaisen autosuunnistuksen avoin kompu: se mittaa matkaa ja aikaa, laskee kumulatiivisen aikaeron sekä tukee TIME- ja SPEED-pistevälejä, JAT/AT-toimintoja, lisämääräystä ja tiekatkoa.

Nykyinen julkaisu on **0.1.2 (Verified-prototyyppi)**. Se perustuu tämän Codex-keskustelun viimeisimpään toteutukseen ja sisältää GitHub-issueiden 6–12 korjaukset; issue #12 on issue #7:n ali-issue. ESP32-S3/ILI9488-versio on asennettu COM7:n kautta kohdelaitteeseen ja käyttäjä on vahvistanut version toimivaksi. Verified-merkintä ei tarkoita tuotantovalmiutta tai turvallisuussertifiointia. Kilpailun etenemiskohdasta tallennetaan siirtymäkohtainen palautussnapshot, mutta kesken olevan välin pulssit ja koko tapahtumahistoria eivät vielä palaudu sähkökatkon jälkeen. Ulkoisen tripnäytön yhteys on kesken eikä erillistä RTC-laitteistoa ole integroitu.

## Käyttäjälle

- [Kilpailupäivän pikaohje](Kilpailupaivan_pikaohje) ohjaa käynnistyksestä
  maaliin ja kokoaa ajon aikana tarvittavat painiketoiminnot.
- [Käyttökulut – koottu määrittely](14_Navigointi_ja_kilpailutoiminnot)
  sisältää pikaohjetta tarkemman kokonaiskuvan.

## Miten tätä wikiä luetaan

Wiki on sekä ihmisen suunnitteluasiakirja että koodia tuottavan työkalun määrittelykonteksti.

1. Sivut **1–13** ovat aihekohtainen toiminnallinen määrittely ja ensisijainen totuus.
2. Sivu **14** kokoaa käyttäjän tärkeimmät käyttökulut ja linkittää aihekohtaisiin sääntöihin. Se ei määrittele samoja arvoja uudelleen.
3. **Codex Developer Spec** johtaa toteutusmallin toiminnallisista sivuista. Jos Codex-sivu ja toiminnallinen sivu ovat ristiriidassa, toiminnallinen sivu voittaa.
4. `Koodimuotoiset nimet` ovat vakaita tunnisteita toteutusta varten. Näytöllä näkyvät tekstit kirjoitetaan esimerkiksi muodossa `AIKAERO`.
5. **MUST** tarkoittaa pakollista, **SHOULD** suositeltavaa ja **MAY** valinnaista käyttäytymistä.

## Toiminnallinen määrittely

| # | Sivu | Pääsisältö |
|---:|---|---|
| 1 | [Tavoite ja käyttöympäristö](1_Tavoite_ja_kayttoymparisto) | Käyttötarkoitus, olosuhteet ja suunnitteluperiaatteet |
| 2 | [Käsitteet](2_Kasitteet) | Termit ja merkkisäännöt |
| 3 | [Laitteisto ja painikkeet](3_Laitteisto_ja_painikkeet) | Prototyypit, fyysiset syötteet ja GPIO-lähtökohta |
| 4 | [Näyttö ja käyttöliittymä](4_Naytto_kilpailutila) | Ajonäkymä, formaatit, profiilit, JAT/AT ja trip-tarkkuus |
| 5 | [Tilat ja jakson kulku](5_Tilat_ja_jakson_kulku) | Lähtö, ajo, vaihtopiste, JAT, odotus ja maali |
| 6 | [Kilpailutyyppi: EMIT ja ei-EMIT](6_Kilpailutyyppi_EMIT_ja_ei_EMIT) | JAT- ja lähtövaihtoehdot |
| 7 | [Matkat ja tripit](7_Matkat_ja_tripit) | Sisäiset matkat, trip, peruutus ja ulkoinen näyttö |
| 8 | [Laskentamallit](8_Laskentamallit) | TIME-, SPEED- ja aikaerolaskenta |
| 9 | [Pisteytys ja tapahtumaloki](9_Pisteytys_ja_tallennus) | Pisteet ja tallennettavat tapahtumat |
| 10 | [Mittis, kalibrointi ja pysyvät asetukset](10_Mittis_ja_kalibrointi) | Kalibrointi ja asetusten säilytys |
| 11 | [Valikko ja syöttö](11_Valikko_ja_syotto) | Navigointi ja muokkausvirrat |
| 12 | [Lisämääräys ja tiekatko](12_Tiekatko_TK) | Korvaavat ajoajat ja rajaukset |
| 13 | [Backlog ja rajaukset](13_Backlog_ja_rajaukset) | Avoimet päätökset ja myöhemmät vaiheet |
| 14 | [Käyttökulut – koottu määrittely](14_Navigointi_ja_kilpailutoiminnot) | Ihmiselle nopea kokonaiskuva |

## Toteuttajan määrittely

1. [Johdanto](Codex_00_Intro)
2. [Arkkitehtuuri](Codex_01_Arkkitehtuuri)
3. [Datamallit](Codex_02_Datamallit)
4. [Tilakoneet](Codex_03_Tilakoneet)
5. [ViewModel ja UI](Codex_04_ViewModel_ja_UI)
6. [Tapahtumat ja syötteet](Codex_05_Tapahtumat_ja_Syotteet)
7. [Laskenta](Codex_06_Laskenta)
8. [Pisteytys](Codex_07_Pisteytys)
9. [Tallennus](Codex_08_Tallennus)
10. [Lisämääräys ja tiekatko](Codex_09_Tiekatko)
11. [Wiki- ja toteutusworkflow](Codex_10_Workflow)

## Määrittelyn tila

Tämä on koodausta edeltävä, kehittyvä määrittely. Vahvistetut päätökset kirjoitetaan aihekohtaiselle sivulle; keskeneräiset asiat kuuluvat [backlogiin](13_Backlog_ja_rajaukset). Muutoksessa pitää päivittää myös vastaava Codex-sivu, jos päätös vaikuttaa datamalliin, tilakoneeseen tai rajapintaan.
