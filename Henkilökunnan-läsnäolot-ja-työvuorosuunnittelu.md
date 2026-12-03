# Henkilökunnan läsnäolot ja työvuorosuunnittelu

Henkilökunnan läsnäoloseuranta palvelee kahta tarkoitusta:

1. **Henkilöstömitoituksen seuranta** — Reaaliaikainen tieto siitä, kuinka monta lasta on yhtä aikuista kohden ryhmässä
2. **Työajan seuranta** — Toteutuneiden työaikojen kirjaaminen palkkahallintoa ja HR-järjestelmäintegraatioita varten

Henkilökunta voi kirjata läsnäolotietoja riippumatta siitä, onko eVakaan haettu tieto yksikön työvuorosuunnitelmasta. Läsnäolotiedot vaikuttavat yksikön henkilöstömitoitukseen ja seurantaraportteihin.

## Työvuorosuunnittelu

Henkilökunnan työvuorosuunnitelmia hallitaan eVakan ulkopuolisessa järjestelmässä. Työvuorot siirtyvät eVakaan integraation välityksellä, joita on toteutettu kahteen järjestelmään: [Titania](https://github.com/espoon-voltti/evaka/wiki/Titania-ty%C3%B6aikaintegraatio) ja [Linkity](https://github.com/espoon-voltti/evaka/wiki/Linkity%E2%80%90ty%C3%B6vuorosuunniteluintegraatio). Työvuorosuunnitelmaa ei voi muokata eVakassa.

Työvuorosuunnitelma määrittää henkilön suunnitellun työvuoron alku- ja loppuajan sekä työvuoron tyypin. Työvuoro voi mennä yön yli, jolloin alku- ja loppuaika ovat eri päivinä. Saman henkilön työvuorosuunnitelmat eivät voi olla päällekkäisiä.

Työvuorosuunnittelu toimii pohjana henkilökunnan läsnäolojen merkitsemiselle. Työvuorosuunnitelman mukaisesta työvuorosta voidaan poiketa erityistilanteissa. Poikkeamien syitä voidaan merkitä läsnäolotyypin avulla (ks. alla).

## Läsnäolotyypit

Sekä työvuorosuunnitelmissa että toteutuneissa läsnäoloissa käytetään samoja tyyppejä. Tyyppi määrittää, lasketaanko henkilö ryhmän käyttöasteeseen.

**Käyttöasteeseen laskettavat tyypit** (henkilö on läsnä ryhmässä):

| Tyyppi | Selite |
|---|---|
| Läsnä (PRESENT) | Normaali läsnäolo ryhmässä |
| Ylityö (OVERTIME) | Työvuorosuunnitelman ylittävä työaika |
| Perusteltu muutos (JUSTIFIED_CHANGE) | Työvuorosta poikkeaminen perustellusta syystä |

**Tyypit, joita ei lasketa käyttöasteeseen** (henkilö ei ole ryhmässä käytettävissä):

| Tyyppi | Selite |
|---|---|
| Koulutus (TRAINING) | Koulutus talon ulkopuolella |
| Työasia (OTHER_WORK) | Muu työ, esim. työpalaveri talon ulkopuolella |
| Muu syy (oma) (SICKNESS) | Henkilökohtainen poissaolosyy |
| Muu syy (lapsi) (CHILD_SICKNESS) | Lapseen liittyvä poissaolosyy |

Muu syy (oma) ja Muu syy (lapsi) tarkoittavat työpäivän keskeytymistä oman tai lapsen sairastumisen vuoksi, ja Titaniaan ne siirtyvät sairauspoissaolon koodeilla. Käyttöliittymän nimissä sairastumista ei mainita. Tyypit vastaavat Titanian syykoodeja, ks. [[Titania-työaikaintegraatio]].

Käytettävissä olevat läsnäolotyypit ovat kuntakohtaisesti konfiguroitavissa. Läsnä-tyyppi on aina käytössä. Lisätyypit määritetään kunnan asetuksissa. Kun vain Läsnä-tyyppi on käytössä, tyyppivalinta ei näy käyttöliittymässä ja kaikki läsnäolot kirjautuvat normaalina läsnäolona.

## Kuka voi kirjautua sisään

Henkilökunnan sisäänkirjautuminen tapahtuu ensisijaisesti henkilökunnan mobiilin kautta. Kaikki roolit eivät voi kirjautua sisään mobiilin kautta:

| Rooli | Voiko kirjautua? | Ryhmärajoitus |
|---|---|---|
| Henkilökunta | Kyllä, jos ryhmäluvitus on | Vain ryhmät, joihin on luvitettu |
| Erityisopettaja | Kyllä, yksikkötason roolin kautta | Mikä tahansa ryhmä yksikössä |
| Varhaiskasvatussihteeri | Kyllä, yksikkötason roolin kautta | Mikä tahansa ryhmä yksikössä |
| Yksikön johtaja | Kyllä, yksikkötason roolin kautta | Mikä tahansa ryhmä yksikössä |

Lisäksi henkilöt, joilla on ryhmäluvitus, näkyvät henkilökuntalistassa riippumatta yksikkötason roolistaan.

## Sisään- ja uloskirjautuminen

Kirjautuessaan sisään henkilö valitsee ryhmän ja syöttää PIN-koodinsa. Kirjautumisaika voi poiketa nykyhetkestä enintään 30 minuuttia, mikä mahdollistaa lähimenneisyyden korjaukset.

Henkilö ei voi olla kirjautuneena useaan ryhmään samanaikaisesti. Jos henkilö kirjautuu sisään toiseen ryhmään ollessaan jo kirjautuneena, ensimmäinen läsnäolo suljetaan automaattisesti.

### Kasvatusvastuullisuus

Sisäänkirjautumisen yhteydessä henkilöltä voidaan kysyä, onko hän kasvatusvastuullinen. Tämä valinta määrittää, lasketaanko henkilön läsnäolo käyttöasteeseen:

- **Valittuna** — läsnäolo kirjataan mitoituskertoimella 7 (henkilö lasketaan käyttöasteeseen)
- **Ei valittuna** — läsnäolo kirjataan mitoituskertoimella 0 (henkilöä ei lasketa käyttöasteeseen)

Valintaruutu näkyy vain, jos henkilölle ei ole määritetty pysyvää mitoituskerrointa kyseisessä yksikössä. Pysyvän kertoimen voi asettaa yksikön johtaja tai pääkäyttäjä, jolloin kerroin otetaan käyttöön automaattisesti eikä valintaruutua näytetä.

Kasvatusvastuullisuutta voi muuttaa jälkikäteen muokkaamalla läsnäoloa. Henkilökuntalistassa kasvatusvastuulliset läsnäolijat on merkitty "K"-merkillä.

### Työvuoropoikkeamien merkitseminen

Järjestelmä vertaa kirjautumisaikaa mahdolliseen työvuorosuunnitelmaan. Poikkeaman raja on 5 minuuttia.

**Sisäänkirjautuminen:**

| Tilanne | Sallitut tyypit |
|---|---|
| Korkeintaan 5 min ennen tai jälkeen työvuoron alun | Normaali läsnäolo — ei erityistä tyyppiä |
| Yli 5 min ennen työvuoron alkua | Ylityö tai perusteltu muutos |
| Yli 5 min työvuoron alun jälkeen | Perusteltu muutos, koulutus tai työasia |

**Uloskirjautuminen:**

| Tilanne | Sallitut tyypit |
|---|---|
| Korkeintaan 5 min ennen tai jälkeen työvuoron lopun | Normaali uloskirjautuminen — ei erityistä tyyppiä |
| Yli 5 min ennen työvuoron päättymistä | Perusteltu muutos, koulutus, työasia, muu syy (oma) tai muu syy (lapsi) |
| Yli 5 min työvuoron päättymisen jälkeen | Ylityö tai perusteltu muutos |

Valittavana ovat vain kunnassa käytössä olevat tyypit.

Jos henkilöllä ei ole työvuorosuunnitelmaa kyseiselle päivälle, merkitään läsnäolo normaalina läsnäolona ilman erityisiä tarkistuksia.

## Läsnäolojen hallinnointi

Yksikön johtajat ja pääkäyttäjät voivat hallinnoida henkilökunnan läsnäoloja yksikön kalenterin henkilökuntanäkymässä. He voivat:

1. Lisätä, muokata ja poistaa läsnäoloja
2. Muuttaa läsnäolotyyppiä
3. Muuttaa ryhmää, johon läsnäolo on kirjattu
4. Korjata automaattisesti katkaistuja läsnäoloja
5. Lisätä ja hallinnoida ulkopuolisen henkilöstön läsnäoloja

Henkilökunta voi muokata vain omia työvuorototeumamerkintöjään.

Jälkikäteen kirjatut ja muokatut saapumis- ja lähtöajat merkitään yksikön kalenterin henkilökuntanäkymässä tähdellä (ks. [Jälkikäteen kirjatut ja muokatut läsnäoloajat](https://github.com/espoon-voltti/evaka/wiki/Yksikkö#jälkikäteen-kirjatut-ja-muokatut-läsnäoloajat)).

## Läsnäolojen automaattinen katkaiseminen

Avoimiksi jääneet sisäänkirjautumiset katkaistaan automaattisesti tunnin välein ajettavassa operaatiossa. Katkaisusäännöt ovat:

1. Jos kirjaus on tyyppiä koulutus, työasia, muu syy (oma) tai muu syy (lapsi) ja alkuaika osuu työvuorosuunnitelmarivin sisään, läsnäolo päätetään työvuorosuunnitelman päättymisaikana.
2. Muissa tapauksissa, mikäli sisäänkirjautumisesta on yli 12 tuntia, asetetaan päättymisajaksi 12 tuntia sisäänkirjautumisesta.

Automaattisesti katkaistut läsnäolot merkitään automaattikatkaistuiksi, ja tämä tieto näkyy käyttöliittymässä.

## Ulkopuolisen henkilöstön läsnäolot

eVakassa voidaan merkitä myös ulkopuolisen henkilöstön (esim. sijaisten) läsnäoloja. Näitä voi kirjata yksikön henkilökunta, jolla on oikeudet ryhmään. Ulkopuoliselle henkilöstölle merkitään nimi, ryhmä, saapumis- ja lähtöaika sekä tieto siitä, vaikuttaako henkilö mitoitukseen.

Ulkopuolisen henkilöstön läsnäoloille ei kirjata tyyppiä eikä niitä verrata työvuorosuunnitelmiin. Myös ulkopuolisten henkilöiden läsnäolot katkaistaan automaattisesti 12 tunnin jälkeen, jos niille ei ole merkitty päättymisaikaa.
