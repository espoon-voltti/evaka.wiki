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

#### Automaattinen muutos

- Tieto henkilön menehtymisestä saadaan DVV:ltä (`DvvModificationsService.kt`)

#### Käyttäjä muuttaa tietoja

TODO: sendFamilyUpdatedMessage joka tarkoittaa GenerateFinanceDecisions koodissa?

- Talouden maksuasetukset muuttuvat (`FeeAlterationController.kt`)
- Vanhemmuustiedot muuttuvat (`ParentshipService.kt`)
- Parisuhteen tiedot muuttuvat (`PartnershipsController.kt`)
- Monistuneet kuntalaiset - raportin yhdistämistoiminnossa (`MergeService.kt`)
- Tuen tarve lisätään / poistetaan / muuttuu (`AssistanceNeedService.kt`)
- Tuen tarpeen palvelusetelikerroin muuttuu (`AssistanceNeedVoucherCoefficientController.kt`)
- Tulot muuttuvat (`IncomeController.kt`)
- Sijoitus muuttuu (`PlacementService.kt`)
- Hakemus hyväksytään ja syntyy sijoitus (`PlacementPlanService.kt`)
- Palveluntarve muuttuu (`ServiceNeedController.kt`)

#### Kuntalainen muuttaa tietoja

- Kuntalainen lopettaa sijoituksen (`PlacementControllerCitizen.kt`)

## Maksupäätökset

## Palvelusetelien arvopäätökset

# Laskutus

# Palveluseteliraportti

# Raportit
