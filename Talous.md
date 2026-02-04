# Talous

eVakan taloustoiminnallisuudet kattavat talouspäätökset, laskutuksen, tuloselvitykset ja niihin liittyvät asetukset.

- [[Talouspäätökset]] — maksupäätökset ja palvelusetelien arvopäätökset
- [[Laskutus]] — laskujen muodostus, siirto ja oikaisut
- [[Tuloselvitys ja tulotiedot|Tuloselvitys-ja-tulotiedot]] — tuloselvitysten käsittely ja tulotietomuistutukset
- [[Perhesuhteet (laskutus)|Perhesuhteet-(laskutus)]] — päämiehisyys, jääkaappipuoliso ja jääkaappilapset
- [[Laitimmaislaskenta|Tuntiperustaisen-palveluntarpeen-toteuman-laskenta-(laitimmaislaskenta)]] — tuntiperustaisen palveluntarpeen toteuman laskenta

# Talousasetukset

## Käyttöliittymässä

### Talouden maksuasetukset

[<img src="images/TaloudenMaksuasetukset.png" width="400"/>](images/TaloudenMaksuasetukset.png)

- enimmäismaksu, pienin perittävä
- tulorajat
- sisaralennukset
- tilapäisen varhaiskasvatuksen maksut

### Palveluntarpeet ja palveluseteliarvot


<img width="451" alt="Palveluntarpeet" src="https://github.com/user-attachments/assets/a0f525c9-d51d-4925-8a9a-e63a4393980e" />


eVakaan voi luoda olemassa oleville palveluntarpeille palvelusetelinarvot. Palvelutarpeissa on kuntakohtaisia eroja ja palveluseteliarvot määrittyvät kuntien omien prosessien mukaan. Palvelusetelien arvoihin lisätään seuraavat tiedot:

- voimassaoloaika
- perusarvo yli 3v ja alle 3v
- mahdolliset kertoimet

Kun palveluseteliarvot on asetettu ja tallennettu, eVaka luo uudet arvopäätösluonnokset seuraavana yönä.

Palvelusetelien osalta tuottajien korvauksiin voidaan käyttää esim. laskuttamista tai suoraa maksatusputkea hyödyntämällä kunnan talousintegraatiota. eVaka tuottaa kuukauden lopussa palveluseteliraportin, josta voidaan tarkistaa maksettavat korvaukset. Raportille päivittyvät käsitellyt arvopäätökset. Se onko yksikkö päiväkoti, perhepäivähoito tms, ei ole palvelusetelien osalta merkitystä.

Taloustiedot näkee vain talouden ja adminin rooleilla. Maksuasetuksia voi muuttaa talouden ja adminin roolilla.

### Yksikön tiedot

- laskutetaanko eVakasta
- järjestämismuoto
- kustannuspaikka
- talouspäätösten käsittelijä (tulee maksupäätökselle, saisi olla pakollinen, nyt jos ei ole annettu, senhetkinen käyttäjä tulee päätöksen käsittelijäksi)

Vain pääkäyttäjä voi muuttaa.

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

# Muistiinpanot ja viestintä

Talous voi lisätä muistiinpanoja ja lähettää viestejä kuntalaiselle aikuisen tiedot näkymässä.

Muistiinpanoja voi lisätä, muokata ja poistaa ja ne näkyvät ainoastaan työntekijän käyttöliittymässä. Uusia viestejä voi lähettää, olemassa oleviin viestiketjuihin voi vastata ja viestiketjun voi arkistoida. Lähetettävät viestit merkitään arkaluoneisiksi, joten kuntalaisen täytyy tunnistautua vahvasti nähdäkseen ja vastatakseen viesteihin.

Sekä viestiketjut että muistiinpanot listataan yhteen listaan uusin ensimmäisenä. Viestiketjuistatä näytetään oletuksena vain uusin viesti, mutta ketju on laajennettavissa näyttämään kaikki ketjun viestit. Lisäksi viestit näkyvät viestit välilehdellä.
