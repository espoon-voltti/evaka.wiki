# eVakan talousasetukset

## Käyttöliittymässä

### Talouden maksuasetukset

[<img src="images/TaloudenMaksuasetukset.png" width="400"/>](images/TaloudenMaksuasetukset.png)

- enimmäismaksu, pienin perittävä
- tulorajat
- sisaralennukset
- tilapäisen varhaiskasvatuksen maksut

Päivittyi ennen kerran kahdessa vuodessa, nykyään jo puolen vuoden välein.

Talouden roolilla voi muuttaa.

### Yksikön tiedot

- laskutetaanko eVakasta
- järjestämismuoto
- kustannuspaikka
- talouspäätösten käsittelijä (tulee maksupäätökselle, saisi olla pakollinen, nyt jos ei ole annettu, senhetkinen käyttäjä tulee päätöksen käsittelijäksi)

Vai pääkäyttäjä voi muuttaa.

## Tietokannassa

- Alueet `care_area`
- palveluntarpeiden maksuihin liittyvät parametrit `service_need_option`, `service_need_option_voucher_value`
- Juhlapyhät `holiday`

Kehittäjät muuttavat näitä asetuksia. Ylläpitokäyttöliittymät puuttuvat.

## Ympäristömuuttujissa

- [EvakaEnv](https://github.com/espoon-voltti/evaka/blob/master/service/src/main/kotlin/fi/espoo/evaka/EvakaEnv.kt) hakee ympäristömuuttujista, esim. suomi.fi viestien konfiguraatiot

Kehittäjät muuttavat näitä asetuksia.

## Koodissa

- [FeatureConfig](https://github.com/espoon-voltti/evaka/blob/master/service/src/main/kotlin/fi/espoo/evaka/shared/FeatureConfig.kt)

  - kuntakohtaisten erojen konfiguaatiot (yleensä oletustoiminnallisuus on Espoon)
  - lukee ympäristömuuttujista integraatioiden parametrit, esim. lähetetäänkö tieto kanssavelallisesta
  - [Espoossa](https://github.com/espoon-voltti/evaka/blob/master/service/src/main/kotlin/fi/espoo/evaka/EspooConfig.kt)
  - [Tampereella](https://github.com/Tampere/trevaka/blob/main/service/src/main/kotlin/fi/tampere/trevaka/TampereConfig.kt)
  - [Oulussa](https://github.com/Oulunkaupunki/evakaoulu/blob/main/service/src/main/kotlin/fi/ouka/evakaoulu/EVakaOuluConfig.kt)

- [EspooInvoiceProducts](https://github.com/espoon-voltti/evaka/blob/master/service/src/main/kotlin/fi/espoo/evaka/invoicing/service/EspooInvoiceProducts.kt) sisältää laskurivien koodit ja näkyvät tekstit

Kehittäjät muuttavat näitä asetuksia.

# Talouspäätöksiin vaikuttavat tiedot

## Perhe

- Perhetiedot (saadaan pääasiassa automaattisesti VTJ:ltä): puoliso, kotiosoite, lapset, MUTTA erityisesti tietoa samassa osoitteessa olevasta "ei-huoltajasta" ei saada
- Perhetietoja muuttaa talous, päiväkoti ja palveluohjauskin

## Perheen tulotiedot

- Kuntalainen toimittaa kaikkien perheen jäsenten tuloselvitykset, jotka käsitellään ja tulotiedot syötetään eVakaan käsin
- Euroopan kemikaaliviraston (ECHA) korotus

## Sijoitus

- Käsitellyn hakemuksen perusteella

## Alennukset, vapautukset ja korotukset

- Erillinen päätös (lisätekstiä sisältävä päätöspohja, joka valitaan maksupäätöstä tehtäessä) alennuksesta tai vapautuksesta. Perheet saavat jopa hakematta, mutta yleensä hakemalla. Hakeminen ei mene eVakan kautta. Päätös tehdään eVakassa manuaalisesti maksupäätöksen tekemisen yhteydessä. Espoossa yksi henkilö tekee näitä. Saa jos perheellä on erityisen vaikea taloudellinen tilanne.
- Korotuksia oli käytössä lähinnä käyttöönotossa, ei enää Espoossa (koska kemikaalivirasto käsitellään automaattisesti)

# Talouspäätökset

### Talouspäätösluonnokset generoidaan (uudelleen) automaattisesti tietojen muuttuessa

- Automatiikan hoitaa `AsyncJob` nimeltä `GenerateFinanceDecisions` (toteutus `FeeDecisionGenerationJobProcessor.kt`)

HUOM: toteutus (7.2.2023) on sellainen, että vaikka vain perheen yksi luonnos generoidaan uusiksi (tai luodaan uusi luonnos), perheen kaikkien muidenkin Luonnos-tilaisten maksupäätösten "Luotu" -päivämäärä päivittyy vastaamaan tämähetkistä päivämäärää, vaikka niitä ei muuten lasketa uusiksi (eikä niihin liittyen päivity tieto siitä, ette ne on luotu uusiksi.

Poikkeus: jos tiedot muuttuu tulevaisuudessa esim. jatkamalla sijoitusta, eVaka ei luo uutta luonnosta vaan siirtää aikaisemman päättymispäivää (joka on jo lähetetty) eteenpäin. Tämä koska päätöksellä ei ole päättymispäivää, mutta laskujen muodostus vaatii ajantasaisen päätöksen. Jos tulevaisuudessa alkava päätös lähetetään, tästä tulee bugi. Päätökset eivät voi olla lähetetty-tilassa päällekäin kannassa. Joten tulevaisuudessa lähetetty päätös estää sitä edeltävän päätöksen voimassaoloajan jatkamisen.

#### Automaattinen muutos

- DVV:n Muutostietopalvelusta saadaan tieto muutoksesta (`DvvModificationsService.kt`)

  - menehtymisestä seuraa generointi suoraan (`DvvModificationsService.kt`)
  - muissa tapauksissa haetaan VTJ:stä viimeisimmät tiedot ja triggeröidään generointi (`UpdateFromVtjAsyncJobProcessor.kt` -> `FridgeFamilyService.kt` -> `ParentshipService.kt`)

#### Käyttäjä muuttaa tietoja

- Vanhemmuustiedot muuttuvat (`ParentshipService.kt`)
- Parisuhteen tiedot muuttuvat (`PartnershipsController.kt`)
- Lapsen alennukset, vapautukset tai korotukset muuttuvat (`FeeAlterationController.kt`)
- Tuen tarve lisätään / poistetaan / muuttuu (`AssistanceNeedService.kt`)
- Tulot muuttuvat (`IncomeController.kt`)
- Hakemus hyväksytään ja syntyy sijoitus (`PlacementPlanService.kt`)
- Sijoitus muuttuu (`PlacementService.kt`)
- Palveluntarve muuttuu (`ServiceNeedController.kt`)
- Monistuneet kuntalaiset - raportin yhdistämistoiminnossa (`MergeService.kt`)
- Talouden maksuasetukset muuttuvat (`FinanceBasicsController.kt`)
- Tuen tarpeen palvelusetelikerroin muuttuu (`AssistanceNeedVoucherCoefficientController.kt`)

#### Kuntalainen muuttaa tietoja

- Kuntalainen lopettaa sijoituksen (`PlacementControllerCitizen.kt`)

## Maksupäätökset

Maksupäätökset ovat (jääkaappi)perhekohtaisia.

Maksupäätös voidaan tehdä, kun on olemassa

- maksuasetukset
- perhe
- sijoitus
- yksikkö, johon on sijoitettu, on eVakasta laskutettava

Maksupäätökset tehdään, vaikka päiväkodin johtaja ei olisi kirjannut palveluntarvetta eVakaan.

TODO: kuva Maksupäätökset -sivulta selitettynä

### Maksupäätösluonnos

Uusi maksupäätösluonnos syntyy automaattisesti, jos

- H)uoltajat: huoltaja tai puoliso on muuttunut
- L)apset: lapset ovat muuttuneet
- M)aksumuutos: lapsikohtainen alennus on muuttunut
- MA)ksuasetusmuutos: maksuasetuksia on muutettu
- P)erhekoko: perhekoko on muuttunut
- PT) PalveluTarve: jonkun lapsen palveluntarve on muuttunut
- S)ijoitus: jonkun lapsen sijoitus on muuttunut
- SA) SisarAlennus: jonkun lapsen sisaralennus on muuttunut
- T)ulot: aikuisen tai lapsen tulot ovat muuttuneet

(Isot kirjaimet yo. listassa näkyvät Muutos-ikoneina Talouden Maksupäätökset-sivulla.)

Normaalissa tapauksessa luodaan uusi luonnos tästä päivästä eteenpäin. Jos tietoja muutetaan historiassa, päivämäärä otetaan muutoksen alkamisesta.

### Maksupäätösten tekeminen

- Talouskoordinaattori tarkistaa Puuttuvat palvelutarpeet -raportteja ja pyytää päiväkodin johtajia korjaamaan
- TODO: Varhaiskasvatuksessa aloittavat lapset - raporttia käytetään - mihin?

- [Prosessikaavio](https://github.com/espoon-voltti/evaka/wiki/Prosessikaaviot)

  - Lähettäminen

#### Nollapäätös

[<img src="images/nollapaatos.png" width="800"/>](images/nollapaatos.png)

- Kun päämiehellä ei enää generoidu laskuja (lapset eivät ole enää maksullisessa hoidossa tai hänen maksupäätöksensä halutaan mitätöidä), generoituu hänelle viimeiseksi erityinen "nollapäätös", eli maksupäätös, jonka summa on nolla. Se näkyy eVakassa luonnoksena, mutta kun se "lähetetään", se vain häviää näkyvistä (eikä asiakkalle lähetetä mitään).

#### Luo takautuvia maksupäätösluonnoksia

eVaka luo muutoksien pohjalla uusia maksupäätösluonnoksia automaattisesti Espoossa menneisyyteen 1.3.2020 asti, mutta ei aikaisempiin (liittyy Espoon käyttöönottoon ja migraatioon). Tämän rajoituksen voi ohittaa päämiehen "Luo takautuvia maksupäätösluonnoksia" -toiminnallisuuden avulla.

## Palvelusetelien arvopäätökset

Palvelusetelien arvopäätökset ovat lapsikohtaisia.

Uusi palvelusetelin arvopäätösluonnos syntyy automaattisesti, jos

- H)uoltajat: huoltaja tai puoliso on muuttunut
- M)aksumuutos: lapsikohtainen alennus on muuttunut
- PUUTTUU: MA)ksuasetusmuutos: maksuasetuksia on muutettu
- O)mavastuuosuus: Omavastuuosuus on muuttunut
- OM) Omavastuuosuus ennen lapsikohtaisia alennuksia on muuttunut
- P)erhekoko: perhekoko on muuttunut
- PA) Perusarvo: palvelusetelin perusarvo on muuttunut
- PS) Palvelusetelin arvo: palvelusetelin arvo on muuttunut
- PT) PalveluTarve: lapsen palveluntarve on muuttunut
- S)ijoitus: jonkun lapsen sijoitus on muuttunut
- SA) SisarAlennus: jonkun lapsen sisaralennus on muuttunut
- T)ulot: aikuisen tai lapsen tulot ovat muuttuneet

(Isot kirjaimet yo. listassa näkyvät Muutos-ikoneina Talouden Arvopäätökset-sivulla.)

- TODO: kuva Arvopäätökset -sivulta selitettynä

- [Prosessikaavio](https://github.com/espoon-voltti/evaka/wiki/Prosessikaaviot)

# Laskutus

Laskutukseen vaikuttaa talouspäätös ja lapsen poissaolot.

Laskujen generointi on manuaalioperaatio:

- Luo laskuluonnokset -toiminnolla luodaan uudet laskuluonnokset ja niitä tarkistellaan ja luodaan uusiksi
- Lopulta tiettynä siirtopäivänä (Espoossa lähetetään tarkasti 14pv ennen kuukauden viimeistä päivää, sillä maksuehto ja eräpäivä tulee laskutusjärjestelmästä, ei eVakasta) kaikki luonnokset siirretään (Espoossa koordinaattorikohtaisesti alueittain) laskutusjärjestelmään (ESPi -> JoTo).

Automaattista hyvityslaskutusta ei vielä 7.2.2023 ole. Automatiikka voisi tulla manuaaliprosessin tielle.

- [Prosessikaavio](https://github.com/espoon-voltti/evaka/wiki/Prosessikaaviot)

- TODO: Espoon laskutussäännöt tarkemmin

- TODO: sopimuspäivälaskutus

- HUOM: laskutuskoodi on aika monoliitti (7.2.2023), olisi pitänyt tehdä kuntakohtainen "laskutusmoottori".

## Laskujen siirtäminen laskutukseen

[<img src="images/SiirraValitutLaskut.png" width="400"/>](images/SiirraValitutLaskut.png)

Laskujen siirtäminen. Huom. Espoossa ESPi ja JoTo määrittelevät laskun päivän ja eräpäivän (tilanne 7.2.2023), joten niiden muuttaminen tässä dialogissa ei vaikuta mitään. Community on vuonna 2023 eläkkeelle jäänyt Espoon laskutusjärjestelmä.

## Laskujen täsmäytys

[<img src="images/LaskujenTasmaytys.png" width="800"/>](images/LaskujenTasmaytys.png)

- Tämä on yhteenveto laskuista, jotka on "Siirretty" -tilassa ja joiden luontipäivämäärä on sen kuukauden aikana, jolle päivämäärä on valittu. Siksi päivämäärä valinnan ei tarvitse olla tarkka.

- Osoitteettomia: nämä on lähetetty laskutusjärjestelmään, mutta niihin on laitettu osoitteeksi Espoossa PL 30, 02070 ESPOON KAUPUNKI. Esim. Espoossa näitä on n. 30 per kk.

- Nollalaskuja: Laskun summa on 0.00, eli merkattu eVakassa lähdetyksi, mutta koska rajapintaan ei lähetetä nollalaskuja, mitään ei ole lähetetty Communityyn / Jotoon. Esim. Espoossa näitä on puolenkymmentä / kk.

- Hetuttomia on massasiirron jälkeen 0, koska hetuttomia ei voi lähettää integraatioon.

- Manuaalisesti lähetettävätkin tulee tuolle raportille, jos ne merkataan lähetetyiksi.

## Laskutuksen korjaus

- Talous korjaa:

  - tulotiedot

- Päiväkodin johtaja korjaa:

  - perhekoko
  - perheen kokoonpano
  - sijoitus tai palveluntarve
  - päiväkirjatiedot

- [Prosessikaavio](https://github.com/espoon-voltti/evaka/wiki/Prosessikaaviot)

- korjauksista voi syntyä uusi maksupäätös; lähetetty lasku korjataan käsin laskutusjärjestelmään (ns. hyvityslasku liittyy erityisesti tähän) tai tehdään korjausrivejä:

### Hyvitykset ja korotukset

[<img src="images/HyvityksetJaKorotukset.png" width="800"/>](images/HyvityksetJaKorotukset.png)

Koska hyvityslaskutoiminnallisuutta ei ole (7.2.2023), osa laskujen korjauksista tehdään syöttämällä kuukauden aikana hyvitys/korotusrivejä etukäteen päämiehen sivulla. eVaka osaa lisätä nämä korjausrivit automaattisesti tuleville laskuille, mahdollisesti jyvittäen (mikäli summa ei sovi yhdelle laskulle).

# Raportit

Taloudessa käytetään seuraavia raportteja:

Maksu-arvopäätösten oikeellisuuden parantamiseen:

- Varhaiskasvatuksessa aloittavat lapset
- Puuttuvat palveluntarpeet

Palvelusetelimaksatukseen:

- Palveluseteliyksiköt

Laskutuksen tarkistukseen:

- Laskujen täsmäytys

Arkistointiin:

- Varhaiskasvatuksessa lopettavat lapset

Oikeus on Espoossa, mutta ei käytetä:

- Perhekonfliktit
- Puuttuvat päämiehet
- Puoliso eri osoitteessa
- Lapsi eri osoitteessa
- Tuen päätökset

# Tuloselvitys ja tulotiedot

Kuntalainen ilmoittaa tulonsa kuntalaisen käyttöliittymän tuloselvitys-lomakkeella.
Talous luo tuloselvityksen perusteella henkilölle tulotiedot, ja merkitsee tuloselvityksen
käsitellyksi.

Henkilön Vanhentuvista tulotiedoista lähetetään tulotietomuistutus jos kaikki ehdot toteutuvat:
 - Tuloselvityksellä on päättymispäivä enintään 1kk päässä tästä päivästä
 - Henkilö kuuluu jääkaappiperheeseen päämiehenä tai puolisona
 - Jääkaappiperheessä on lapsi jolla on maksullinen sijoitus päättymispäivän jälkeisenä päivänä
 - Henkilöllä ei ole ole olemassa käsittelemätöntä tuloselvitystä joka on joko kuukautta uudempi tai sen päättymispäivä ulottuu tulotietojen vanhenemispäivän yli