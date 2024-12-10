# Asianhallintaprosessit

Evakassa on toteutettu seuraavat asianhallintaprosessit:
* Palvelun hakeminen (vaka-, esiopetus- tai kerhohakemus)
* Maksupäätökset
* Arvopäätökset
* Tuen päätökset
* Pedagogiset asiakirjat (esim vasu tai leops)

Jokainen järjestelmään asianhallintaprosessin kautta syntyvä tehtävä saa uniikin tehtävänumeron, joka on muotoa `numero/tehtäväluokka/vuosi`:
* numero: juokseva numero (erillinen sekvenssi jokaiselle tehtäväluokalle ja vuodelle)
* tehtäväluokka: kunnan tiedolla ohjaus -suunnitelmassa (TOS) määritelty tunniste prosessikuvaukselle
* vuosi: vuosi jolloin tehtävä luotiin

Pedagogisten asiakirjojen kohdalla tehtäväluokka syötetään osaksi lomakepohjan tietoja niihin lomakkeisiin joihin liittyy asianhallintaa. Muiden prosessien tehtäväluokat asetetaan järjestelmän konfiguraatioon.

Jokaiselle tehtävälle tallennetaan myös karkea tilahistoria. Mahdolliset tilat ovat yhteisiä:
* `INITIAL`: Asian vireillepano / -tulo
* `PREPARATION`: Asian valmistelu
* `DECIDING`: Päätöksenteko
* `COMPLETED`: Toimeenpano / Päättäminen / Sulkeminen
Näiden tilojen välillä liikutaan vain eteenpäin (lineaarinen tilakone). Tilat 1 ja 4 ovat pakollisia, tilat 2 ja 3 ovat käytössä vain osassa prosesseja. Kun tilaan siirrytään kirjataan ylös ajanhetki ja siirtymän aiheuttanut käyttäjä, joka voi olla myös järjestelmä. Samaan tilaan ei mennä kahta kertaa, vaan ainoastaan ensimmäinen kerta kirjataan ylös.

## Prosessien määrittelyt

Kuvataan eri prosesseihin liittyvä logiikka.

### Hakemukset
todo

### Maksu- ja arvopäätökset
Tilaan `INITIAL` mennään kun päätösluonnos syntyy. Teknisesti tämä kirjaus tehdään takautuvasti vasta kun luonnos hyväksytään. Tilaan `DECIDING` mennään kun päätösluonnos hyväksytään. Tilaan `COMPLETED` mennään kun päätös on lähetetty suomi.fi kautta tai merkitty käsin postitetuksi.

### Tuen päätökset
todo

### Pedagogiset asiakirjat
todo

# Arkistointi
todo