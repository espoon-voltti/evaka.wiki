# Arkistointi-integraatio

eVaka tukee arkistointi-integraatiota mahdollistamalla muokautuspuolen toteutuksen yhteiseen `ArchivalIntegrationClient` rajapintaan. Jokaiselle arkistoitavalle dokumenttityypille tulee toteuttaa oma logiikka tai tarjota tyhjä toteutus. Arkistointiratkaisun tarjoaminen on pakollista mukautuskohtaisessa konfiguraatiossa. Mikäli arkistointia ei käytetä, tulee tarjota tyhjä totetutus, esimerkiksi `ArchivalIntegrationClient.FailingClient`, joka tuottaa virheen mikäli sitä kutsutaan.

Arkistointi-integraation toteutukset ovat lähtökohtaisesti dokumenttityyppikohtaisia. Tällä hetkellä integraation rajapinta mahdollistaa seuraavien dokumenttityyppien arkistointitoteutukset:
- lasten asiakirjat (`ArchivalIntegrationClient#uploadChildDocumentToArchive`)
- paikkapäätökset (`ArchivalIntegrationClient#uploadDecisionToArchive`)
- maksupäätökset (`ArchivalIntegrationClient#uploadFeeDecisionToArchive`)
- arvopäätökset (`ArchivalIntegrationClient#uploadVoucherValueDecisionToArchive`)

## Lasten asiakirjojen arkistointi

Kun asiakirjapohja asetetaan arkistoitavaksi siihen tulee syöttää arkistoinnin metatiedot: asiatunnus, salassapidettävyystiedot ja säilytysaika. 

Ensisijaisesti lasten asiakirjoista arkistoidaan seuraavat:
- Vasu (Varhaiskasvatussuunnitelma) 
- Leops (Lapsen esiopetuksen oppimissuunnitelma) 
- Hojks (Henkilökohtaisen opetuksen järjestämistä koskeva suunnitelma) 
- pedagoginen arvio 
- pedagoginen selvitys

Systemaattisen integraation kautta tehtävän arkistoinnin piirissä ovat kuitenkin kaikki arkistointitarpeellisiksi merkittyjen pohjien asiakirjat. Pohjiin syötetyt tiedot mahdollistavat yhtenäisen ja suoraviivaisemman arkistointimateriaalin kokoamisen kaikille asiakirjapohjamallilla luoduille dokumenteille.

Pohjaan kirjattujen metatietojen lisäksi arkistointi-integraation saataville tuodaan asianhallintaprosessin tiedot `case_process` taulusta. Asianhallintarakenteen perusteella arkistoitavalle dokumentille voidaan määritellä yksilöivä tunniste koostuen asiatunnuksesta, asiakirjan vuodesta ja näiden yhdistelmälle ylläpidettävästä juoksevasta numerosta.

Näiden lisäksi tarjolle nostetaan asiakirjaan liittyvän henkilön ja dokumenttisisällön tiedot. Lisäksi tarjotaan arkistointiprosessin laukaisseen tahon identifioiva tunnus, jolla voidaan erotella automaattiset ja käsin käynnistetyt arkistointioperaatiot. Näiden avulla mukautuskohtaisen integraation tulee koostaa arkistointirajapintaansa vastaava metatietodokumentaatio ja toimittaa eteenpäin PDF-dokumenttisisältö.

## Muiden dokumenttien arkistointi

Yleistä tukea muille dokumenttityypeille rakennetaan tarpeen mukaan. Yhteiseen integraatiorajapintaan sekä eVakan tietomalliin on rakennettu tuki myös paikka-, maksu- ja arvopäätösten arkistoinnille. Uudet dokumenttityypit rakennetaan luomalla integraatiorajapintaan uusia toteutettavia metodeja ja mahdollistamalla tarvittavat merkinnät arkistoinnista dokumenttien tietomalliin. 

Muokattaviin lomakepohjiin perustuvien lasten asiakirjojen ulkopuolella ei ole käytössä vastaavaa pääkäyttäjien metatietojen syöttömahdollisuutta, mutta useille dokumenttityypeille (hakemus, maksupäätös, arvopäätös) on rakennettu asianhallintaprosessin mukainen metatietorakenne `case_process` tauluun. Tässä käytetään kuntakohtaiseen konfiguraatioon kirjattuja asiatunnuksia ja säilytysaikoja. Näiden dokumenttityyppien arkistointitoteutuksessa tulee kerätä asiakirjapohjia vastaavat metadata-tiedot `case_process`-malliin ja konfiguraatioihin pohjaten.

Itse dokumenttien arkistointipoiminta on eriytetty instanssikohtaiseksi toteutukseksi, jotta eri toimijoilla olisi mahdollisuus päättää itse arkistoinnin laajuudesta ja varoajoista dokumenttityypin sisällä. Tarkempi asiakirjatyyppiin perustuva logiikka tuleekin toteuttaa erikseen esimerkiksi ajastettuun tausta-ajoon liittyvään funktioon.

### Paikkapäätökset

Paikkapäätösten arkistoinnissa on syytä huomata, että eVaka luo asianhallinta- ja metatietoja hakemuksille (`application`-taulu), ei itse päätöksille. Näin ollen päätös on asianhallinnan näkökulmasta vain hakemusprosessin viimeinen vaihe. Tämä tarkoittaa, että arkistoitavan paikkapäätöksen metatiedot tulee päätellä siihen liittyvän hakemuksen metatiedoista ja yleisestä `featureConfig` kokonaisuuden alla olevista metatietoasetuksista. Esimerkiksi esiopetushakemus voi tuottaa sekä esiopetus- että varhaiskasvatuspäätöksen (täydentävä), jolloin esiopetushakemukselle konfiguroitu tehtäväluokitus (process definition number) ei kuntakohtaisista vaatimuksista riippuen välttämättä kelpaa suoraan arkistoitaville päätösasiakirjalle.

Paikkapäätöksen arkistointimerkintä (`archived_at`) tehdään suoraan päätökseen liittyen `decision`-tauluun.

### Maksu- ja arvopäätökset

Talouspäätökset ovat tyypillisesti toistuvasta automatisoidusta luonteestaan johtuen runsaslukuisin arkistoitava päätös. eVakan asianhallintaprosessi tuottaa metatiedot ja asianhallintahistorian suoraan talouspäätöksiin liittyen. Tällöin `case_process` viittaus (`process_id`) syntyy suoraan `fee_decision` ja `voucher_value_decision` -tauluihin. Myös arkistointimerkintä leimataan näiden taulujen `archived_at`-sarakkeeseen.

## Ajastettu massa-arkistointi

Ajastettu dokumenttien arkistointi on toteutettu kuntakohtaisesti käyttäen eVakan tausta-ajo -mekanismia (`AsyncJob`). Yksittäisen dokumentin arkistointia varten, jokainen arkistointirajapinnan metodi on rekisteröity omaan asiakirjatyyppikohtaiseen tausta-ajoon. Näitä ajoja varten on käytössä erillinen `archival` niminen tausta-ajoallas. Tämän altaan ajojen rinnakkaisuutta ja taajuutta voidaan konfiguroida seuraavien ympäristömuuttujien avulla:
- `evaka.archival_pool_throttle_interval_seconds`
  - ohjaa ajojen maksimaalista taajuutta
  - oletusarvo: 0 (ei viivettä)

- `evaka.archival_pool_concurrency`
  - ohjaa rinnakkaisten tausta-ajojen maksimimäärää
  - oletusarvo: 4
  - rinnakkaisuuden ja taajuusrajoituksen yhtäaikaista käyttöä ei suositella

Ajastetun massa-arkistoinnin kulku:
- kuntakohtainen ajastettu arkistointiajo (`ScheduledJob`) luo sille määritellyn poimintalogiikan perusteella n kappaletta asiakirjatyyppikohtaisia ytimen arkistointipalveluun (`ArchivalService`) rekisteröityjä tausta-ajoja (`ArchiveChildDocument`, `ArchiveDecision`, `ArchiveFeeDecision`, `ArchiveVoucherValueDecision`)
- arkistoinnille pyhitetty ytimen `archival` tausta-ajoallas ottaa ajot työn alle heti ja suorittaa niitä oman rinnakkaisuus- ja taajuuskonfiguraationsa perusteella

## Arkistointi-integraation toteutuksia
- [Särmä-integraatio (Espoo)](https://github.com/espoon-voltti/evaka/wiki/S%C3%A4rm%C3%A4-arkisto-integraatio)
- [Tampereen seudun arkistointi-integraatiot (Tampere: Frends, Nokia, Pirkkala ja Kangasala: Tweb)](https://github.com/espoon-voltti/evaka/wiki/Tampereen-seudun-arkistointi-integraatiot)

Toteutusten tekniset kuvaukset, esimerkkiviestit ja skeemaviittaukset ovat eVakan repossa hakemistossa [`docs/archival`](https://github.com/espoon-voltti/evaka/tree/master/docs/archival).

Uutta integraatiota suunnittelevalle: [Uuden kunnan arkistointi-integraatio](https://github.com/espoon-voltti/evaka/wiki/Uuden-kunnan-arkistointi-integraatio)