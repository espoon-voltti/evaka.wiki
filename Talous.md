# eVakan talousasetukset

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

# Talouspäätöksiin vaikuttavat tiedot

## Perhe

- Perhetiedot (saadaan pääasiassa automaattisesti DVV:ltä): puoliso, kotiosoite, lapset, MUTTA erityisesti tietoa samassa osoitteessa olevasta "ei-huoltajasta" ei saada
- Perhetietoja muuttavat talous, päiväkoti ja palveluohjaus

Perhekokoon lasketaan päämies, mahdollinen puoliso ja alle 18-vuotiaat lapset. Perhekoon on oltava vähintään 2 (päämies + vähintään yksi lapsi).

Kun molemmat puolisot ovat eri lasten päämiehiä, perheet yhdistetään yhden päämiehen alle. Päämieheksi valitaan:

1. Se kumman alaisuudessa on enemmän lapsia
2. Tasatilanteessa se kumman nuorin lapsi on nuorempi
3. Muuten puoliso

## Perheen tulotiedot

Kuntalainen toimittaa kaikkien perheen jäsenten tuloselvitykset, jotka käsitellään ja tulotiedot syötetään eVakaan käsin.

Tulotiedoilla on neljä tyyppiä:

- **Tulotiedot ilmoitettu** — varsinaiset tulotiedot, joiden perusteella maksu lasketaan
- **Korkein maksuluokka hyväksytty** — perhe hyväksyy enimmäismaksun ilmoittamatta tuloja
- **Tulotiedot puutteelliset** — tulotiedot ovat osittain puutteelliset
- **Tulotietoja ei ole** — tulotietoja ei ole lainkaan

Jos kenenkään perheen aikuisen tulotietoja ei ole ilmoitettu, peritään enimmäismaksu.

Euroopan kemikaaliviraston (ECHA) korotus (käytössä vain Espoossa): Lapsen maksuun lisätään automaattisesti 93 €/kk, jos jompikumpi perheen aikuisista työskentelee Euroopan kemikaalivirastossa.

## Sijoitus

Sijoitus syntyy käsitellyn hakemuksen perusteella. Talouspäätös edellyttää, että lapsi on sijoitettuna yksikköön jota laskutetaan eVakasta (maksupäätös) tai palveluseteliyksikköön (arvopäätös).

Seuraavat sijoitustyypit eivät koskaan synnytä talouspäätöksiä: kerho, koululaisten vuorohoito ja tilapäiset sijoitukset.

## Palveluntarve

Palveluntarve kertoo lapsen hoitoajan laajuuden ja vaikuttaa maksun suuruuteen kerrointen kautta. Jos palveluntarvetta ei ole erikseen kirjattu, käytetään sijoitustyypin oletuspalveluntarvetta.

Palveluntarpeeseen liittyy:

- **Maksukerroin** (0–1): skaalaa maksua hoitotuntien mukaan (esim. osapäiväinen vs. kokopäiväinen)
- **Sopimuspäivät kuukaudessa** (valinnainen)
- Palvelusetelipäätöksiä varten lisäksi palvelusetelin arvo ja kerroin (erikseen alle 3-vuotiaille ja 3 vuotta täyttäneille)

## Alennukset, vapautukset ja korotukset

Lapselle voidaan kirjata maksumuutoksia (alennuksia, vapautuksia tai korotuksia) tietyille ajanjaksoille. Maksumuutos voi olla euromääräinen tai prosenttipohjainen. Maksumuutokset lasketaan perusmaksun päälle järjestyksessä — alennukset pienentävät maksua, korotukset suurentavat. Maksu ei voi mennä alle nollan.

## Tukikerroin (arvopäätökset)

Arvopäätöksissä palvelusetelin perusarvoon voidaan soveltaa tukikerrointa, joka nostaa setelin arvoa erityistä tukea tarvitsevilla lapsilla. Oletusarvo on 1,0, mutta se voi olla suurempi (esim. 1,5 tai 3,0).

# Talouspäätökset

Talouspäätöksiä on kahdenlaisia:

- **Maksupäätös**: perhekohtainen päätös varhaiskasvatusmaksun suuruudesta. Yksi päätös kattaa koko perheen (päämies, puoliso ja kaikki lapset, joilla on sijoitus). Maksupäätös on laskutuksen perusta.
- **Arvopäätös** (palveluseteli): lapsikohtainen päätös palvelusetelin arvosta, joka maksetaan yksityiselle palveluntuottajalle. Arvopäätös sisältää myös perheen omavastuuosuuden.

Talouspäätösluonnokset generoidaan uudelleen kun niihin vaikuttavat tiedot muuttuvat sekä lisäksi joka yö.

## Maksupäätökset

Maksupäätökset ovat perhekohtaisia. Ne lähetetään kuntalaiselle ja hänen kanssavelalliselle puolisolleen. Päätöksessä kerrotaan varhaiskasvatusmaksun suuruus, ja sen perusteella eVaka muodostaa kuukausittain laskut.

Maksupäätös voidaan tehdä, kun on olemassa:

- maksuasetukset
- perhe
- sijoitus
- yksikkö, johon on sijoitettu, on eVakasta laskutettava

Maksupäätökset tehdään, vaikka päiväkodin johtaja ei olisi kirjannut palveluntarvetta eVakaan. Tällöin käytetään oletuspalveluntarvetta, jonka voi määrittää kuntakohtaisesti.

### Maksupäätösluonnos

Uusi maksupäätösluonnos syntyy automaattisesti, jos

- H)uoltajat: huoltaja- tai puolisotieto on muuttunut
- L)apset: lapset ovat muuttuneet
- M)aksumuutos: lapsikohtainen alennus on muuttunut
- MA)ksuasetusmuutos: maksuasetuksia on muutettu
- P)erhekoko: perhekoko on muuttunut
- PT) PalveluTarve: jonkun lapsen palveluntarve on muuttunut
- S)ijoitus: jonkun lapsen sijoitus on muuttunut
- SA) SisarAlennus: jonkun lapsen sisaralennus on muuttunut
- T)ulot: aikuisen tai lapsen tulot ovat muuttuneet

(Isot kirjaimet yo. listassa näkyvät Muutos-ikoneina Talouden Maksupäätökset-sivulla.)

### Maksun laskenta

Maksu lasketaan jokaiselle perheen lapselle erikseen:

1. **Perusmaksu**: `tulomaksuprosentti(perhekoko) × min(kokonaistulot − alaraja, yläraja − alaraja)`. Kokonaistulot = aikuisten tulot + kyseisen lapsen omat tulot (lapsen omat tulot vaikuttavat vain hänen omaan maksuunsa). Jos kenenkään aikuisen tulotietoja ei ole ilmoitettu, peritään enimmäismaksu. Tulos pyöristetään kokonaisiin euroihin.
2. **Sisaralennus**: Lapset järjestetään syntymäajan mukaan nuorimmasta vanhimpaan (tasatilanteessa henkilötunnuksen ja tunnisteen mukaan). Nuorin lapsi maksaa täyden maksun. Toiseksi nuorin saa sisarusalennuksen ja kolmannesta lapsesta eteenpäin vielä suuremman alennuksen. Vain ne lapset, joilla on talouspäätöksen synnyttävä sijoitus kyseisellä ajanjaksolla, lasketaan mukaan järjestykseen.
3. **Palveluntarpeen kerroin**: maksu kerrotaan palveluntarpeen kertoimella.
4. **Vähimmäismaksutarkistus**: jos maksu jää alle pienimmän perittävän maksun, maksu nollautuu.
5. **Maksumuutokset**: alennukset, vapautukset ja korotukset lasketaan järjestyksessä. Maksu ei voi mennä alle nollan.

#### Nollapäätös

[<img src="images/nollapaatos.png" width="800"/>](images/nollapaatos.png)

Kun päämiehelle ei enää generoidu laskuja (lapset eivät ole enää maksullisessa varhaiskasvatuksessa tai takautuva muutos aiheuttaa voimassa olevan maksupäätöksen mitätöitymisen kokonaan), generoituu hänelle viimeiseksi erityinen "nollapäätös", eli maksupäätös, jonka summa on nolla. Nollapäätös näkyy eVakassa luonnoksena, mutta kun se "lähetetään", se vain päättää voimassa olevan maksupäätöksen ja häviää näkyvistä (eikä asiakkaalle lähetetä mitään).

### Generointialgoritmi

Uudet luonnokset muodostetaan tietylle päämiehelle seuraavan logiikan mukaisesti.

#### Muutoksen vaikutusten selvitys

Kun jonkun henkilön tiedot muuttuvat, järjestelmä etsii kaikki muut henkilöt, joihin muutos mahdollisesti vaikuttaa:

- Henkilön nykyiset ja entiset puolisot
- Henkilön nykyiset ja entiset lapset
- Kyseisten lasten muut päämiehet
- Voimassa olevissa päätöksissä mainitut aikuiset ja lapset

#### Aikavälijaottelu

Algoritmin ydinajatus on jakaa aikajana jaksoihin, joiden sisällä mikään lähtötieto ei muutu (atomiset aikavälit). Jaon aiheuttavat kaikki päivämäärät, joissa mikä tahansa seuraavista alkaa, päättyy tai muuttuu:

- Perhesuhteet
- Tulotiedot
- Sijoitukset
- Palveluntarpeet
- Maksuasetukset
- Palveluntarpeiden maksutiedot
- Maksumuutokset
- Voimassa olevat päätökset
- (Arvopäätöksissä) tukikerroin
- (Arvopäätöksissä) lapsen 3-vuotispäivää seuraavan kuukauden ensimmäinen päivä

Jokaiselle aikavälille kerätään kaikkien lähtötietojen sen hetkinen tilanne ja muodostetaan yksi päätösluonnos.

#### Vaihe I, luonnosten muodostaminen

1. Haetaan päämiehen entiset maksupäätökset.
2. Haetaan päämieheen liittyvät perhesuhteet (puolisot, lapset, puolisoiden lapset). Jokaiselle atomiselle aikavälille valitaan tosiasialliseksi perheen päämieheksi joko generoinnin kohdehenkilö tai puoliso. Päämieheksi valitaan se kumman alaisuudessa on enemmän lapsia tai tasatilanteessa kummalla on nuorin lapsi. Mikäli kohdehenkilö on aikavälillä perheen päämies, merkitään lapsiksi molempien lapset, muuten ei lapsia.
3. Haetaan kaikkien kohdan 2 perheiden henkilöiden tulotiedot.
4. Haetaan kaikkien kohdan 2 perheiden lasten sijoitus- ja palveluntarvetiedot. Kerhosijoitukset, koululaisten vuorohoitosijoitukset ja tilapäiset sijoitukset jätetään kokonaan pois (eivät vaikuta myöskään sisarusalennukseen).
5. Haetaan kaikkien kohdan 2 perheiden lasten maksumuutokset/huojennokset/korotukset (FeeAlterations).
6. Haetaan maksurajat (FeeThresholds).
7. Haetaan palveluntarpeiden maksutiedot (ServiceNeedOptionFee).
8. Muodostetaan kohdista 2-7 atomiset aikavälit ja kerätään jokaisesta maksuperustetietue (FeeBasis). Maksuperustetietue sisältää muiden tietojen kuten perhekoon lisäksi listan lapsimaksuperusteita (ChildFeeBasis). Niiden muodostamiseksi järjestetään perheen lapset iän mukaan (tasatilanteessa hetun ja id:n), poislukien ne, joille ei ole kohdan 4 sijoitustietoa, ja merkitään lapsen järjestysnumero lapsimaksuperusteeseen. Lisäksi merkitään lapsen muiden maksumuutosten joukkoon ECHA-korotus mikäli aikavälillä joku perheen aikuisista työskentelee tulotietojen mukaan Euroopan kemikaalivirastossa.
9. Muodostetaan jokaisesta edellisen kohdan maksuperustetietueesta varsinainen maksupäätös. Tässä lapsirivit muodostetaan lapsimaksuperusteista seuraavien kohtien 10-14 mukaisesti.
10. Mikäli sijoituksen päätöstyyppinä ei ole maksupäätös (esim. lapsi on palveluseteliyksikössä), ei muodosteta lapsiriviä. Huom: Sisarusalennusvaikutus säilyy koska lapsien järjestysnumerot tallennettiin aiemmin.
11. Lasketaan sisarusalennus lapsen järjestysnumeron perusteella. Alennusmäärät haetaan kohdan 7 tiedoista (Tampere?), tai jos niitä ei ole, niin kohdan 6 tiedoista.
12. Otetaan perusmaksu (baseFee) kohdan 7 tiedoista (Tampere?), tai lasketaan se kohdan 6 tiedoista perhekoon ja tulotietojen perusteella.
13. Lasketaan maksu ennen maksumuutoksia (feeBeforeAlterations) vähentämällä sisarusalennus perusmaksusta ja kertomalla tulos palveluntarpeen kertoimella (feeCoefficient).
14. Lasketaan lopullinen maksu (finalFee) lisäämällä/vähentämällä maksumuutokset.
15. Maksupäätöksen kokonaismaksu muodostuu lapsirivien summasta.

#### Vaihe II, luonnosten yhdistely ja karsiminen

Suoritetaan jokaiselle vaiheessa I muodostetulle luonnokselle seuraavat askeleet:

1. Mikäli lähetetyissä aktiivisissa maksupäätöksissä on jo riittävän samanlainen päätös, voidaan tämä luonnos pudottaa pois. Riittävän samanlainen määritellään niin, että lähetetyn päätöksen aikaväli sisältää luonnoksen koko aikavälin ja päätösten muu sisältö on riittävän sama. Tässä on lisäksi huomioitava, että mikäli joku muu edellisen vaiheen luonnoksista tulisi lähetettäessä mitätöimään kyseisen lähetetyn päätöksen tai lyhentämään sen kestoa niin, ettei se enää sisällä koko luonnoksen aikaväliä, ei luonnosta tällöin kuitenkaan saa pudottaa pois.
2. Jos luonnoksessa ei ole yhtään lapsiriviä (tyhjä tai mitätöivä päätös) eikä sillä aikavälillä ole minään päivänä aktiivista päätöstä, voidaan luonnos pudottaa pois.
3. Yhdistetään peräkkäiset sisällöltään riittävän identtiset luonnokset.
4. Suoritetaan kohta 1 vielä uudelleen.
5. Mikäli ohitetut luonnokset tilassa löytyy täsmälleen samalle aikavälille sisällöltään riittävän identtinen luonnos, pudotetaan tämä luonnos pois.

#### Vaihe III, muutosten tallennus

1. Poistetaan kaikki vanhat luonnokset.
2. Tallennetaan tilalle uudet luonnokset. Mikäli poistetuissa luonnoksissa oli identtisiä luonnoksia uusiin verrattuina, kopioidaan niistä luontipäivämäärät uusiin.

## Palvelusetelien arvopäätökset

Palvelusetelien arvopäätökset ovat lapsikohtaisia. Ne koskevat lapsia, jotka on sijoitettu yksityiseen palveluseteliyksikköön. Arvopäätös kertoo palvelusetelin arvon, joka maksetaan palveluntuottajalle, sekä perheen omavastuuosuuden.

Uusi palvelusetelin arvopäätösluonnos syntyy automaattisesti, jos

- H)uoltajat: huoltaja tai puoliso on muuttunut
- L)apset: lapset ovat muuttuneet
- M)aksumuutos: lapsikohtainen alennus on muuttunut
- MA)ksuasetusmuutos: maksuasetuksia on muutettu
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

- [Prosessikaavio](https://github.com/espoon-voltti/evaka/wiki/Prosessikaaviot)

### Arvopäätöksen laskenta

1. **Omavastuuosuus** lasketaan samalla logiikalla kuin maksupäätöksen maksu (perusmaksu, sisaralennus, kerroin, maksumuutokset).
2. **Palvelusetelin perusarvo** valitaan lapsen iän mukaan:
   - Alle 3-vuotiaat: suurempi perusarvo (alle 3v -arvo)
   - 3 vuotta täyttäneet: normaali perusarvo
   - Ikäraja on lapsen 3-vuotispäivää seuraavan kuukauden ensimmäinen päivä (jos syntynyt kuukauden 1. päivänä, tasan 3 vuotta myöhemmin)
3. **Palvelusetelin arvo** = palvelusetelin arvo × tukikerroin, pyöristettynä kokonaisiin euroihin.

## Palvelusetelien automaattinen maksatus

Palvelusetelien automaattinen maksatus on kuntakohtainen toiminnallisuus, jossa Palveluseteliyksiköt-raportin aineistosta muodostuu palvelusetelien maksatusaineisto. Palveluseteliyksiköt-raporttiin muodostuu aineistoa lähetettyjen arvopäätösten mukaisesti. Raportissa on asetettu lukkiutumispäivämäärä, mikä on kuntakohtaisesti määritettävissä. Maksatusaineisto siirretään kunnan prosessien mukaisesti integraation välityksellä kunnan talousjärjestelmään.
Siirto tapahtuu eVakan Talous-välilehden Maksatus-kohdasta ja se toimii samalla tavalla kuin laskujen siirto.

Maksatusaineiston tilat ovat seuraava:

- Luonnos
- Tarkastettu
- Siirretty

## Päätöksen elinkaari

### Tilat

| Tila | Kuvaus |
|------|--------|
| Luonnos | Automaattisesti generoitu, odottaa taloushenkilöstön käsittelyä |
| Ohitettu | Taloushenkilöstö on tietoisesti hylännyt luonnoksen — samansisältöistä luonnosta ei generoida uudelleen |
| Odottaa lähetystä | Hyväksytty, jonossa automaattista Suomi.fi-lähetystä varten |
| Odottaa manuaalista lähetystä | Hyväksytty, vaatii manuaalisen toimituksen |
| Lähetetty | Toimitettu onnistuneesti |
| Mitätöity | Peruttu päällekkäisyyden ratkaisun seurauksena |

Voimassa olevia päätöksiä ovat tilassa Lähetetty, Odottaa lähetystä ja Odottaa manuaalista lähetystä olevat päätökset. Samalle päämiehelle (maksupäätös) tai lapselle (arvopäätös) voi olla vain yksi voimassa oleva päätös kullekin päivälle.

### Päätöksen tyypit

Sekä maksu- että arvopäätöksillä on tyyppi:

- **Tavallinen** — normaali päätös
- **Huojennushakemus hylätty** — huojennushakemus on hylätty
- **Huojennushakemus hyväksytty osittain** — huojennus on myönnetty osittain
- **Huojennushakemus hyväksytty** — huojennus on myönnetty kokonaan

Tyyppiä voi muuttaa luonnos-tilassa.

### Hyväksyminen ja lähettäminen

1. Taloushenkilöstö tarkistaa luonnokset ja hyväksyy ne.
2. Järjestelmä tarkistaa päällekkäisyydet voimassa olevien päätösten kanssa (katso alla).
3. Tyhjät päätökset (ei lapsia maksupäätöksessä, setelin arvo 0 arvopäätöksessä) poistetaan lähettämisen sijaan.
4. Lähetystapa määräytyy seuraavasti:
   - Tavallinen päätös + yhteystiedot kunnossa → automaattinen lähetys Suomi.fi:n kautta
   - Tavallinen päätös + puuttuvat yhteystiedot → manuaalinen lähetys
   - Huojennuspäätökset → manuaalinen lähetys
   - Henkilölle on merkitty pakollinen manuaalinen lähetys → manuaalinen lähetys
5. Päätökselle annetaan päätösnumero.
6. PDF-asiakirja luodaan.
7. Päämiehelle lähetetään sähköposti-ilmoitus.

### Päällekkäisyyksien ratkaisu hyväksyttäessä

Hyväksyttäessä uusia päätöksiä järjestelmä ratkaisee päällekkäisyydet voimassa olevien päätösten kanssa.

**Päällekkäisyyksien tunnistaminen:**

- Maksupäätöksissä: aikavälit menevät päällekkäin ja jompikumpi aikuinen (päämies tai puoliso) esiintyy molemmissa päätöksissä
- Arvopäätöksissä: aikavälit menevät päällekkäin ja sama lapsi esiintyy molemmissa päätöksissä

**Lähetystä odottavien päätösten käsittely:**

- Maksupäätöksissä: jos päällekkäinen päätös odottaa vielä lähetystä, kyseisen päämiehen luonnokset ohitetaan varoituksella
- Arvopäätöksissä: jos päällekkäinen päätös odottaa vielä lähetystä, koko toiminto keskeytyy virheellä

**Jo lähetettyjen päätösten käsittely:**

Uudet luonnokset käsitellään aikajärjestyksessä (aikaisin ensin). Kukin uusi luonnos joko mitätöi tai lyhentää päällekkäisen lähetetyn päätöksen:

- **Mitätöinti**: jos uuden luonnoksen alkupäivä on sama tai aikaisempi kuin vanhan päätöksen alkupäivä
- **Lyhennys**: jos uuden luonnoksen alkupäivä on vanhan päätöksen alkupäivän jälkeen — vanhan päätöksen loppupäivä siirretään uuden alkupäivää edeltäväksi

Esimerkki: Voimassa oleva päätös kattaa 1.1.–31.12. Hyväksytään kaksi uutta luonnosta: 1.3.–30.6. ja 1.7.–31.12.

1. Käsitellään 1.3. luonnos: 1.3. > 1.1. → vanha päätös lyhennetään kattamaan 1.1.–28.2.
2. Käsitellään 1.7. luonnos: vanha päätös päättyy jo 28.2. → ei enää päällekkäisyyttä, ei muutosta.

### Takautuvat päätökset

Päätös on takautuva, jos sen voimassaolon alkupäivä on ennen lähetyskuukauden 1. päivää. Takautuvat päätökset vaativat erillisen hyväksynnän.

eVaka luo uusia luonnoksia automaattisesti kuntakohtaisesti määriteltyyn aikaisimpaan päivämäärään asti. Tämän rajoituksen voi ohittaa päämiehen "Luo takautuvia maksupäätösluonnoksia" -toiminnallisuuden avulla.

# Laskutus

Laskutukseen vaikuttaa talouspäätös ja lapsen poissaolot. Laskujen muodostamisen yksityiskohdat on kuvattu sivulla [Laskujen muodostus](Laskujen-muodostus).

Laskujen generointi on manuaalioperaatio:

- Luo laskuluonnokset -toiminnolla luodaan uudet laskuluonnokset ja niitä tarkistellaan ja luodaan uusiksi
- Lopulta tiettynä siirtopäivänä kaikki luonnokset siirretään laskutusjärjestelmään.

## Laskujen siirtäminen laskutukseen

[<img src="images/SiirraValitutLaskut.png" width="400"/>](images/SiirraValitutLaskut.png)

Laskujen siirtäminen tapahtuu dialogista, jossa valitaan laskun päivämäärä ja eräpäivä. Kunnan laskutusjärjestelmä voi kuitenkin yliajaa nämä päivämäärät omilla arvoillaan.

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

Päämiehen sivulla voi syöttää manuaalisia hyvitys- ja korotusrivejä. eVaka lisää nämä korjausrivit automaattisesti tuleville laskuille. Jos hyvityksen summa ei mahdu yhdelle laskulle, jäljelle jäävä osuus siirtyy seuraaville kuukausille.

Takautuvat laskutusperustemuutokset käsitellään oikaisulaskuilla, katso [Laskujen muodostus — Oikaisulaskut](Laskujen-muodostus#oikaisulaskut).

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
 - Tulotiedoissa on päättymispäivä enintään 1kk päässä tästä päivästä
 - Henkilö kuuluu jääkaappiperheeseen päämiehenä tai puolisona
 - Jääkaappiperheessä on lapsi jolla on maksullinen sijoitus päättymispäivän jälkeisenä päivänä
 - Henkilöllä ei ole ole olemassa käsittelemätöntä tuloselvitystä joka on joko kuukautta uudempi tai sen päättymispäivä ulottuu tulotietojen vanhenemispäivän yli

Tulotietomuistutuksia lähetetään kolme: yksi neljä viikkoa ennen tulotiedon päättymispäivää, toinen kaksi viikkoa ennen, ja kolmas päättymispäivän jälkeisenä päivänä. Kolmas viesti on ilmoitus siitä että koska tulotietoja ei päivitetty, on tulotiedot merkitty puutteellisiksi ja maksu on merkitty korkeimpaa maksuluokkaan.

Uudelle asiakkaalle lähetetään tulotietomuistutus jos kaikki ehdot toteutuvat:
- Tulotietoa ei ole tai tulotiedossa on päättymispäivä enintään 1kk päässä tästä päivästä
- Henkilö kuuluu jääkaappiperheeseen päämiehenä tai puolisona
- Jääkaappiperheessä on lapsi, jonka sijoitus alkaa tässä kuussa
- Jääkaappiperheessä ei ole jo toista lasta sijoituksessa
- Henkilöllä ei ole olemassa käsittelemätöntä tuloselvitystä

# Muistiinpanot ja viestintä

Talous voi lisätä muistiinpanoja ja lähettää viestejä kuntalaiselle aikuisen tiedot näkymässä. 

Muistiinpanoja voi lisätä, muokata ja poistaa ja ne näkyvät ainoastaan työntekijän käyttöliittymässä. Uusia viestejä voi lähettää, olemassa oleviin viestiketjuihin voi vastata ja viestiketjun voi arkistoida. Lähetettävät viestit merkitään arkaluoneisiksi, joten kuntalaisen täytyy tunnistautua vahvasti nähdäkseen ja vastatakseen viesteihin. 

Sekä viestiketjut että muistiinpanot listataan yhteen listaan uusin ensimmäisenä. Viestiketjuistatä näytetään oletuksena vain uusin viesti, mutta ketju on laajennettavissa näyttämään kaikki ketjun viestit. Lisäksi viestit näkyvät viestit välilehdellä.