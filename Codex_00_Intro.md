# Codex Developer Spec – 00 Intro

Tämä on toteuttajille tarkoitettu tekninen spesifikaatio. Se täydentää Wiki-speksiä:

- määrittelee rautariippumattoman “core”-kerroksen
- määrittelee tapahtumapohjaisen rajapinnan (event loop)
- ehdottaa datamallit ja tilakoneet suoraan koodattavaksi
- ohjaa multi-portti (ESP32-S3/C5/C6 + eri näytöt) -arkkitehtuuriin

Tavoite: sama core-logiikka, eri portit (HAL + UI + ajurit).
