# eVakan talousasetukset

## Käyttöliittymässä

### Talouden maksuasetukset

[<img src="images/TaloudenMaksuasetukset.png" width="200"/>](images/TaloudenMaksuasetukset.png)

- enimmäismaksu, pienin perittävä
- tulorajat
- sisaralennukset
- tilapäisen varhaiskasvatuksen maksut

### Yksikön tiedot

- laskutetaanko eVakasta
- järjestämismuoto
- kustannuspaikka
- talouspäätösten käsittelijä (ei pakollinen tieto)

## Tietokannassa

TODO: käyttöliittymä

- Alueet `care_area`
- palveluntarpeiden maksuihin liittyvät parametrit `service_need_option`, `service_need_option_voucher_value`
- Juhlapyhät `holiday`

## Koodissa

- [FeatureConfig](https://github.com/espoon-voltti/evaka/blob/master/service/src/main/kotlin/fi/espoo/evaka/shared/FeatureConfig.kt)
  - [Espoossa](https://github.com/espoon-voltti/evaka/blob/master/service/src/main/kotlin/fi/espoo/evaka/EspooConfig.kt)
    - lukee ympäristömuuttujia, esim. integraatioiden parametrit, lähetetäänkö tieto kanssavelallisesta
  - [Tampereella](https://github.com/Tampere/trevaka/blob/main/service/src/main/kotlin/fi/tampere/trevaka/TampereConfig.kt)
  - [Oulussa](https://github.com/Oulunkaupunki/evakaoulu/blob/main/service/src/main/kotlin/fi/ouka/evakaoulu/EVakaOuluConfig.kt)

## Ympäristömuuttujissa

- [EvakaEnv](https://github.com/espoon-voltti/evaka/blob/master/service/src/main/kotlin/fi/espoo/evaka/EvakaEnv.kt)
  - esim. suomi.fi viestien konfiguraatiot

# Talouspäätöksiin vaikuttavat tiedot

## Perhe

- Perhetiedot VTJ:ltä: puoliso, kotiosoite, lapset

## Perheen tulotiedot

- Kuntalainen toimittaa kaikkien perheen jäsenten tuloselvitykset, jotka käsitellään ja tulotiedot syötetään eVakaan käsin
- Euroopan kemikaaliviraston (ECHA) korotus

## Sijoitus

- Käsitellyn hakemuksen perusteella

## Alennukset, vapautukset ja korotukset

- Korotuksia oli käytössä lähinnä käyttöönotossa, ei enää Espoossa (koska kemikaalivirasto käsitellään automaattisesti)
- Erillinen päätös (päätöspohja valitaan maksupäätöstä tehtäessä) alennuksesta tai vapautuksesta. Perheet saavat jopa hakematta, mutta yleensä hakemalla. Hakeminen ei mene eVakan kautta. Päätös tehdään eVakassa manuaalisesti maksupäätöksen tekemisen yhteydessä. Espoossa yksi henkilö tekee näitä.

# Talouspäätökset

### Talouspäätösluonnokset generoidaan (uudelleen) automaattisesti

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

# Laskutus

# Palveluseteliraportti

# Raportit
