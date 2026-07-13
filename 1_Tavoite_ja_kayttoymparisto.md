# 1. Tavoite ja käyttöympäristö

## Tuotteen tavoite

AS-kompu auttaa autosuunnistuskilpailijaa ajamaan jokaisen jakson ihanneajassa. Se:

- näyttää reaaliaikaisen kumulatiivisen **aikaeron** ihanteeseen
- tukee pistevälejä, joille annetaan joko ajoaika (`TIME`) tai tasalukuinen keskinopeus (`SPEED`)
- tukee vaihtopisteitä, AT-pisteitä, JAT-asemia ja maalia
- tukee sekä EMIT- että ei-EMIT-kilpailuja
- laskee ja tallentaa jaksojen virhepisteet
- tukee lisämääräystä ja tiekatkoa
- pitää kilpailijan tripin erillään laskennassa käytettävistä matkoista.

AS-kompu on MIT-lisensoitu. Kaupallinen käyttö ja vaihtoehtoiset laitetoteutukset ovat sallittuja ja toivottavia.

## Käyttöympäristö

Laitetta käytetään liikkuvassa autossa vaikeassa maastossa. Auto heiluu ja tärisee, valaistus vaihtelee ja käyttäjän huomio kuuluu ensisijaisesti reittiin ja liikenteeseen.

Näistä seuraavat pakolliset suunnitteluperiaatteet:

- Käyttö perustuu fyysisiin, sormessa tuntuvasti napsahtaviin painikkeisiin. Kosketusnäyttö ei ole ensisijainen syöttötapa.
- Ajon aikana tarvittavat arvot ovat suuria, korkeakontrastisia ja paikoiltaan vakaita.
- Näyttö ei käytä yksiköitä tai selitteitä normaalissa kilpailukäytössä, kun esitysmuoto tekee sisällön yksiselitteiseksi.
- Valinnainen selitetila saa lisätä himmeät otsikot, mutta se ei saa siirtää tai pienentää numeroita.
- Käyttäjän ei pidä joutua selaamaan valikkoa normaalin pistevälin ajon aikana.
- Värillä ei saa olla yksinään merkitystä; sijainti, muoto ja typografia välittävät saman tiedon.

## Arkkitehtuuritavoite

Kilpailulogiikka on rautariippumaton. Sama core MUST toimia useilla ESP32-varianteilla, näytöillä ja painikeporteilla. Rautakohtainen portti vastaa GPIO:sta, näytöstä, kellosta ja pysyvästä tallennuksesta.

Katso myös [arkkitehtuurimalli](Codex_01_Arkkitehtuuri).
