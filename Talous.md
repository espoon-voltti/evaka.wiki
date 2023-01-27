# eVakan talousasetukset

## Käyttöliittymässä

### Talouden maksuasetukset

[<img src="images/TaloudenMaksuasetukset.png" width="200"/>](images/TaloudenMaksuasetukset.png)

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

- Korotuksia oli käytössä lähinnä käyttöönotossa, ei enää Espoossa (koska kemikaalivirasto käsitellään automaattisesti)
- Erillinen päätös (päätöspohja valitaan maksupäätöstä tehtäessä) alennuksesta tai vapautuksesta. Perheet saavat jopa hakematta, mutta yleensä hakemalla. Hakeminen ei mene eVakan kautta. Päätös tehdään eVakassa manuaalisesti maksupäätöksen tekemisen yhteydessä. Espoossa yksi henkilö tekee näitä. Saa jos perheellä on erityisen vaikea taloudellinen tilanne.

# Talouspäätökset

### Talouspäätösluonnokset generoidaan (uudelleen) automaattisesti tietojen muuttuessa

- Automatiikan hoitaa `AsyncJob` nimeltä `GenerateFinanceDecisions` (toteutus `FeeDecisionGenerationJobProcessor.kt`)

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

TODO: kuva Maksupäätökset -sivulta selitettynä

### Maksupäätösluonnos

Uusi maksupäätösluonnos syntyy, jos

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

### Maksupäätösten tekeminen

- Talouskoordinaattori tarkistaa Puuttuvat palvelutarpeet -raportteja ja pyytää päiväkodin johtajia korjaamaan
- TODO: Varhaiskasvatuksessa aloittavat lapset - raporttia käytetään - mihin?

- TODO: [Prosessikaavio](https://github.com/espoon-voltti/evaka/wiki/Prosessikaaviot) ajan tasalla?

  - Lähettäminen
  - Nollapäätökset (laskutuksen katkaisu) ja niiden "lähettäminen"

## Palvelusetelien arvopäätökset

Palvelusetelien arvopäätökset ovat lapsikohtaisia.

Uusi palvelusetelin arvopäätösluonnos syntyy, jos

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

- TODO: [Prosessikaavio](https://github.com/espoon-voltti/evaka/wiki/Prosessikaaviot) ajan tasalla?

# Laskutus

Laskutukseen vaikuttaa talouspäätös ja lapsen poissaolot.

- TODO: [Prosessikaavio](https://github.com/espoon-voltti/evaka/wiki/Prosessikaaviot) ajan tasalla?

- TODO: Espoon laskutussäännöt tarkemmin

## Laskutuksen korjaus

- Talous korjaa:

  - tulotiedot

- Päiväkodin johtaja korjaa:

  - perhekoko
  - perheen kokoonpano
  - sijoitus tai palveluntarve
  - päiväkirjatiedot

- korjauksista voi syntyä uusi maksupäätös; lähetetty lasku korjataan käsin laskutusjärjestelmään (ns. hyvityslasku liittyy erityisesti tähän)

- TODO: [Prosessikaavio](https://github.com/espoon-voltti/evaka/wiki/Prosessikaaviot) ajan tasalla?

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
