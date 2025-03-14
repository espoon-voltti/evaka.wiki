# Päämiehisyys / jääkaappilapset

TODO

# Jääkaappipuoliso

TODO

# Automaatio hakemuksen pohjalta

Kun hakemus siirretään sijoitettaviin, yritetään sen pohjalta luoda perhesuhteita. 

Lähtökohtaisesti päämieheksi otetaan hakemuksen tekijä. Jos kuitenkin hakemuksen tekijä ei ole ennestään minkään perheen päämies JA hakemukselle merkitty puoliso asuu samassa osoitteessa JA on ennestään jonkun perheen päämies, käytetään tällöin päämiehenä puolisoa.

Kaikille hakemuksella oleville lapsille yritetään lisätä päämieheksi tämä henkilö. Mikäli heillä on jo päämies, jää uusi suhde konflikti-tilaan luonnokseksi.

Hakemukselle merkitty puoliso merkitään hakemuksen tekijän puolisoksi riippumatta osoitteista. Jos jommalla kummalla on jo puoliso, jää tämä suhde konflikti-tilaan luonnokseksi.

# Automaatio VTJ-tiedon pohjalta

Kun henkilö/huoltajuustietoja päivitetään VTJ:stä, yritetään sen pohjalta luoda perhesuhteita. 

Ensin selvitetään perheen päämies. Lähtökohtaisesti se on huoltaja, jonka tietoja päivitetään. Jos kuitenkin hänellä on tällä hetkellä evakassa jääkaappipuoliso, joka asuu samassa osoitteessa ja joka on jo tällä hetkellä jonkin perheen päämies, käsitellään tätä puolisoa perheen päämiehenä.

Seuraavaksi kerätään kaikki näiden henkilöiden huollettavat,
* jotka eivät ole hetuttomia
* jotka ovat alle 18v
* jotka asuvat samassa osoitteessa perheen päämiehen kanssa
* joilla ei ole sijaishuoltajaa
* joiden päämiehenä ei ennestään ole kyseinen päämies

Näille lapsille yritetään lisätä päämieheksi edellä määritelty perheen päämies 18-vuotis syntymäpäivään asti. Alkupäväksi tulee lapsen syntymäpäivä mikäli lapsi on alle 3kk vanha, muuten päivotyshetki. Mikäli lapsella on jo samalla aikavälillä joku muu päämies, jää tämä suhde konflikti-tilaan luonnokseksi.