# 12. Tiekatko (TK)

Tiekatko on kilpailijan käytössä oleva toiminto, jolla korvataan yksi tai useampi pisteväli yhdellä korvaavalla ajoajalla.

## Periaate

- TK käynnistetään TK-napilla.
- TK alkaa **edellisen vaihtopisteen alusta** (eli sen pisteen alusta, jossa normaali pisteväli on alkanut).
- TK:n aikana vaihtopistepainalluksia voidaan tehdä “tarvittava määrä heti tai myöhemmin”; nämä painallukset **ohitetaan** (ne vain siirtävät nykyistä vaihtopistettä eteenpäin, eivät muuta laskentaa).
- TK päättyy, kun TK-nappia painetaan uudelleen **vaihtopisteessä, josta jatketaan normaaliin ajomääräykseen seuraavalle pistevälille**.

## TK-tavoiteajat ja eskalointi

TK käyttää tavoiteaikoja:

- 11 min → 21 min → 31 min

TK aktivoitaessa tavoite on 11 min.

Määritelmät:

- `t_real_TK` = kulunut aika TK:n aloituksesta (s)
- `TK_target` = aktiivinen tavoite (s)

TK-delta:

- `delta_TK = TK_target - t_real_TK`

Eskalointi:

- kun `delta_TK` saavuttaa 0 ja olisi menossa negatiiviseksi (myöhä), tavoite vaihtuu heti seuraavaan:
  - 11 → 21
  - 21 → 31
- 31 min jälkeen tavoite ei enää kasva; delta saa mennä negatiiviseksi.

Pistenäyttö TK-tilassa näyttää `delta_TK` sekunteina (desimaalit pois kuten muualla).

## TK:n päättyminen ja ilmoitus

Kun TK päätetään:

- näytetään 10 s ajan teksti `TK11min` tai `TK21min` tai `TK31min` sen mukaan, mikä tavoite oli aktiivinen päättymishetkellä
- tämän jälkeen normaali TIME/SPEED-laskenta jatkuu siitä vaihtopisteestä, jossa TK päätettiin

## Jakson päättyminen TK-tilassa

Jos jakso päättyy (JAT/M) TK:n ollessa aktiivinen, TK päättyy siinä.
