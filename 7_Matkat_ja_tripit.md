# 7. Matkat ja tripit

## Sisäinen matka (laskentaan)

Laskenta käyttää omaa sisäistä matkamittausta, joka perustuu nopeussignaalin pulssiin ja kalibrointikertoimeen.

- Sisäinen pistevälimatka `s_segment` nollataan aina vaihtopistepainalluksessa.
- SPEED-laskenta käyttää `s_segment`-matkaa.
- Sisäiseen matkaan ei saa vaikuttaa kilpailijan trip-reset tai jalkanollaus.

## Trip

Trip on kilpailijan vapaa matkamittari:

- Trip reset / jalkanollaus nollaa Tripin
- Trip ei vaikuta ihanneaikaan eikä pisteisiin

Backlog: toinen trip (Trip B) ja mahdollisuus nollata se jalkanollauksella.
