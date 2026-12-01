# Laskutus

Laskutukseen vaikuttaa talouspäätös ja lapsen poissaolot. Laskujen generointi on manuaalioperaatio:

- Luo laskuluonnokset -toiminnolla luodaan uudet laskuluonnokset ja niitä tarkistellaan ja luodaan uusiksi
- Lopulta tiettynä siirtopäivänä kaikki luonnokset siirretään laskutusjärjestelmään.

## Laskutettavat sijoitustyypit

Kaikki sijoitukset eivät tuota laskuja. Seuraavat sijoitustyypit ovat laskutettavia:

| Sijoitustyyppi | Koodi |
|---|---|
| Varhaiskasvatus | `DAYCARE` |
| Osapäiväinen varhaiskasvatus | `DAYCARE_PART_TIME` |
| 5-vuotiaiden varhaiskasvatus | `DAYCARE_FIVE_YEAR_OLDS` |
| 5-vuotiaiden osapäiväinen varhaiskasvatus | `DAYCARE_PART_TIME_FIVE_YEAR_OLDS` |
| Esiopetus ja liittyvä varhaiskasvatus | `PRESCHOOL_DAYCARE` |
| Esiopetuksen liittyvä varhaiskasvatus | `PRESCHOOL_DAYCARE_ONLY` |
| Esiopetuksen kerho | `PRESCHOOL_CLUB` |
| Valmistava opetus ja liittyvä varhaiskasvatus | `PREPARATORY_DAYCARE` |
| Valmistavan opetuksen liittyvä varhaiskasvatus | `PREPARATORY_DAYCARE_ONLY` |
| Tilapäinen kokopäiväinen varhaiskasvatus | `TEMPORARY_DAYCARE` |
| Tilapäinen osapäiväinen varhaiskasvatus | `TEMPORARY_DAYCARE_PART_DAY` |

Seuraavat sijoitustyypit **eivät** tuota laskuja:

| Sijoitustyyppi | Koodi |
|---|---|
| Kerho | `CLUB` |
| Esiopetus | `PRESCHOOL` |
| Valmistava opetus | `PREPARATORY` |
| Koululaisten vuorohoito | `SCHOOL_SHIFT_CARE` |

Tilapäiset sijoitukset (`TEMPORARY_DAYCARE`, `TEMPORARY_DAYCARE_PART_DAY`) ovat laskutettavia, mutta niiden laskutus poikkeaa muista sijoituksista, katso [Tilapäiset sijoitukset](#tilapäiset-sijoitukset).

## Laskun elinkaari

Lasku kulkee seuraavien tilojen kautta:

```
Luonnos ──┬──> Siirretty ──> Oikaistu
          │
          └──> Siirretään manuaalisesti ──> Siirretty

Oikaisuluonnos ──> Siirretty ──> Oikaistu
```

- **Luonnos**: Laskuluonnos, jota voi vielä muokata. Luonnokset luodaan uudelleen joka kerta kun "Luo laskuluonnokset" -toiminto ajetaan.
- **Siirretään manuaalisesti**: Lasku, jota ei voitu lähettää automaattisesti integraation kautta (esim. puuttuva hetu). Käsitellään ja merkitään siirretyksi manuaalisesti.
- **Siirretty**: Lasku on siirretty kunnan laskutusjärjestelmään.
- **Oikaisuluonnos**: Oikaisulasku, joka odottaa käsittelyä. Syntyy automaattisesti kun laskutusperusteet muuttuvat jo siirretyn laskun osalta.
- **Oikaistu**: Alkuperäinen lasku, joka on korvattu oikaisulaskulla.

## Laskuluonnosten muodostaminen

Laskuluonnosten luominen on manuaalinen operaatio, joka käynnistetään "Luo laskuluonnokset" -painikkeella. Toiminto luo laskuluonnokset edelliselle kuukaudelle. Luonnokset voi luoda uudelleen niin monta kertaa kuin tarvitaan — jo siirrettyihin laskuihin ei kosketa, eikä maksupäätösten perusteella muodosteta uutta luonnosta päämiehelle, jolla on kuukaudelta jo Siirretty- tai Siirretään manuaalisesti -tilassa oleva lasku. Tilapäisistä sijoituksista ja uusista korjausriveistä hänelle voi kuitenkin muodostua uusi luonnos.

Luonnosten muodostaminen etenee perheittäin:

1. Haetaan päämiehen maksupäätökset ja lasten sijoitukset kuukauden ajalta.
2. Perheen lapset järjestetään iän mukaan nuorimmasta vanhimpaan. Järjestystä käytetään tilapäisten sijoitusten sisarushinnan määrittämiseen; muiden sijoitusten sisaralennus tulee maksupäätökseltä.
3. Jokaisen lapsen sijoitusajat leikataan maksupäätöksen voimassaolojaksoilla. Näin yhdelle lapselle voi syntyä useita laskurivejä, jos maksupäätös tai sijoitus vaihtuu kesken kuukauden.
4. Kullekin jaksolle lasketaan kuukausimaksu tai päivähinta sijoituksen tyypin mukaan.

Laskua ei luoda, jos sen loppusumma jää alle kuntakohtaisen vähimmäissumman (oletuksena rajaa ei ole). Laskun alue määräytyy perheen nuorimman lapsen sijoitusyksikön mukaan.

## Kanssavelallinen

Laskulle merkitään kanssavelallinen (codebtor), kun seuraavat ehdot täyttyvät:

- Kaikki päämiehen maksupäätökset laskutuskuukaudelta viittaavat samaan puolisoon.
- Kyseinen puoliso on huoltaja tai päämies vähintään yhdelle lapselle jokaisella maksupäätöksellä.

## Kokonaisen kuukauden ja osakuun laskutus

### Kokonainen kuukausi

Kun lapsi on sijoitettuna koko kuukauden ajan ja maksupäätös on voimassa koko kuukauden, laskutetaan yksi rivi: määrä 1, yksikköhinta = kuukausimaksu.

### Osakuukausi

Kun lapsi aloittaa tai lopettaa varhaiskasvatuksessa kesken kuukauden, lasketaan osakuun lasku päivähinnoilla. Osakuun lasku syntyy myös silloin, kun maksupäätös vaihtuu kesken kuukauden.

**Päivähinnan jakaja** on kuukauden arkipäivien lukumäärä. Jos kunnassa on otettu käyttöön sopimuspäivälaskutus (`useContractDaysAsDailyFeeDivisor`), jakajana käytetään lapsen sopimuspäivien määrää.

Päivähinta = kuukausimaksu ÷ jakaja.

Päivähintoja peritään niiltä päiviltä, jolloin lapsen yksikkö on toiminnassa ja lapsella on sijoitus voimassa.

## Toimintapäivät

Yksikön toimintapäivät määräytyvät seuraavasti:

- Peruspäivät ovat yksikön määritellyt aukiolopäivät (tyypillisesti ma–pe).
- Jos yksikkö tarjoaa vuorohoitoa ja lapsen palveluntarpeessa on vuorohoito, käytetään yksikön vuorohoidon toimintapäiviä, jotka voivat ulottua viikonloppuihin.
- Vuorohoidossa peritään enintään 5 toimintapäivää viikossa.
- Toimintapäivien kokonaismäärä kuukaudessa ei voi ylittää kuukauden arkipäivien määrää.

## Maksumuutokset

Maksupäätöksellä voi olla lapsikohtaisia maksumuutoksia (fee alteration): alennuksia, korotuksia tai huojennuksia. Kukin maksumuutos tuottaa laskulle oman rivin omalla tuotekoodillaan.

Maksumuutos voi olla prosenttimääräinen tai absoluuttinen euromäärä. Alennukset ja huojennukset vähentävät laskun summaa, korotukset lisäävät.

## Poissaolojen käsittely

Poissaolot vaikuttavat laskuun kolmella mekanismilla, jotka käsitellään seuraavassa järjestyksessä:

### 1. Sopimuspäivien ylitys

Kun lapsella on sopimuspäivät ja hän on läsnä useampana päivänä kuin sopimus sallii, ylimääräisistä päivistä laskutetaan päivähintaa, joka on lapsen kuukausimaksu jaettuna sopimuspäivien määrällä. Ylitys ei kuitenkaan nosta lapsen laskutusta yli sen maksun, joka lapselle tulisi kokopäiväisestä varhaiskasvatuksesta (perusmaksu sisaralennuksen ja maksumuutosten jälkeen). Jos läsnäolopäiviä on enemmän kuin konfiguroitava kynnys (`maxContractDaySurplusThreshold`), peritään suoraan tämä kokopäiväinen maksu ylityksen erittelyn sijaan.

Kuntakohtaisella asetuksella ylitystä laskettaessa läsnäolopäiviksi voidaan laskea myös poissaolot, paitsi suunnitellut poissaolot ja maksuttomat poissaolot (Maksuton poissaolo). Poissaolotyyppi Maksuton päivä lasketaan tällöin läsnäolopäiväksi.

Sopimuspäivien ylitystä ei sovelleta, jos lapsi on koko kuukauden sairaana tai poissa kaikkina toimintapäivinä.

### 2. Päiväkohtaiset hyvitykset

Tietyistä poissaoloista hyvitetään päiväkohtaisesti:

- **Maksuton päivä** — hyvitetään aina.
- **Maksuton poissaolo** (kuntakohtaisesta poissaolokyselystä) — hyvitetään kun konfiguroitu käyttöön (`freeAbsenceGivesADailyRefund`).
- **Vanhempainvapaa** — hyvitetään lapsen 2-vuotispäivään asti (2-vuotispäivä mukaan lukien).

Hyvitys lasketaan: lapsen jakson maksu maksumuutoksineen ÷ jakaja × hyvityspäivien määrä. Osakuukaudella jakajana on jakson laskutettavien päivien määrä. Jos hyvitettäviä päiviä on vähintään yhtä monta kuin kuukauden laskutettavia toimintapäiviä, hyvitetään koko summa.

### 3. Kuukausikohtaiset poissaoloalennukset

Sovelletaan ensimmäinen täsmäävä sääntö:

- Kaikki toimintapäivät sairauspoissaoloa → **100 % alennus**.
- Vähintään 11 päivää sairauspoissaoloa → **50 % alennus**.
- Kaikki toimintapäivät poissaoloa (mikä tahansa syy) → **50 % alennus**.

## Maksuton heinäkuu ja maksuton kuukausi

### Maksuton heinäkuu

Heinäkuu on maksuton lapselle, jolla on ollut laskutettava sijoitus jokaisena kuukautena elo–kesäkuussa (edellisen vuoden elokuusta laskutusvuoden kesäkuuhun). Jos kunnassa on konfiguroitu `freeJulyStartOnSeptember`, sijoitusta vaaditaan vasta syyskuusta alkaen.

Tilapäiset sijoitukset eivät kerrytä oikeutta maksuttomaan heinäkuuhun.

### Kuntakohtainen maksuton kuukausi

Kunnat voivat toteuttaa oman logiikan maksuttomille kuukausille laajennuspisteen (`InvoiceGenerationLogicChooser`) kautta. Tämä mahdollistaa esimerkiksi muiden kuukausien maksuttomuuden omilla säännöillä.

Tampereella kesäkuu on maksuton lapselle, jolle on [poissaolokyselyn](Loma-ajat-ja-toimintakaudet#poissaolokyselyt) perusteella kirjattu maksuton poissaolo kaikille toimintapäiville jollakin kyselyn vaihtoehtoisista jaksoista.

## Pyöristyskorjaus

Kun lapsella on yksi maksupäätös mutta useita päivähinnoiteltuja rivejä (esimerkiksi yksikön vaihtuessa kesken kuukauden), päivähintojen pyöristyksistä voi kertyä pieni ero kuukausimaksuun verrattuna. Jos ero on alle 0,20 €, laskulle lisätään pyöristyskorjausrivi, joka tasoittaa summan vastaamaan kuukausimaksua.

## Laskujen korjausrivit

Päämiehen sivulla voi syöttää manuaalisia hyvitys- ja korotusrivejä. Nämä lisätään laskulle automaattisesti laskuluonnosten muodostamisen yhteydessä.

- **Korotusrivit** lisätään laskulle sellaisenaan.
- **Hyvitysrivit** käsitellään suurimmasta pienimpään. Kutakin hyvitystä sovelletaan enintään sen verran, ettei laskun loppusumma laske alle nollan.
- Jos hyvitys ei mahdu kokonaan yhdelle laskulle, jäljelle jäävä osuus siirtyy seuraavan kuukauden laskulle.
- Jos päämiehelle ei muuten muodostu kuukaudelle laskua, korotusriveistä muodostetaan oma lasku.

## Tilapäiset sijoitukset

Tilapäisten sijoitusten laskutus poikkeaa muista sijoituksista:

- Hinta määräytyy maksuasetuksista (FeeThresholds), ei maksupäätöksestä.
- Hintaan vaikuttaa onko sijoitus kokopäiväinen vai osapäiväinen, sekä lapsen järjestysnumero perheen lasten joukossa (sisaralennus).
- Laskutettava määrä on läsnäolopäivien määrä eli toimintapäivät, joille ei ole merkitty poissaoloa. Kuntakohtaisella asetuksella osapäiväisen tilapäisen varhaiskasvatuksen poissaolopäivät voidaan jättää vähentämättä.

## Oikaisulaskut

Jos laskutusperusteisiin tulee muutoksia laskun lähettämisen jälkeen, muodostetaan oikaisulaskuja. Oletuksena oikaisulaskut muodostetaan joka yö, mutta päämiehen sivulla laskut-osiossa on myös painike, josta oikaisulaskujen muodostamisen voi suorittaa kyseiselle päämiehelle. Oikaisulaskuja muodostetaan enintään 12 kuukautta taaksepäin.

Oikaisulaskujen muodostus on oletuksena pois päältä. Sen voi konfiguroida päälle asettamalla ympäristömuuttujan `EVAKA_REPLACEMENT_INVOICES_START=YYYY-MM`, missä `YYYY-MM` (esim. `2025-01`) määrittää sen kuukauden josta lähtien oikaisulaskuja muodostetaan. Oikaisulaskujen käyttöönotto kestää vuoden, ja tänä siirtymäaikana em. kuukautta vanhemmat muutokset pitää yhä laskea käsin ilman eVakan oikaisulaskuja. Alkupäivämäärä pitää asettaa, koska ilman sitä eVaka ei voi tietää mitkä laskumuutokset on käsitelty jo eVakan ulkopuolella, ja tämä aiheuttaisi suuren määrän turhia oikaisulaskuja.

Muutoksia, jotka aiheuttavat oikaisulaskun, ovat kaikki laskuun vaikuttavat muutokset, eli uudet maksupäätökset, takautuvat muutokset päiväkirjamerkinnöissä ja muutokset hyvitys-korotusriveihin. Oikaisulasku muodostetaan aina, jos tällä hetkellä voimassa olevilla tiedoilla laskun loppusumma eroaa alkuperäisen laskun loppusummasta. Oikaisulasku muodostetaan myös, jos päämiehelle ei ole kuukaudelta siirretty laskua lainkaan, mutta nykyisillä tiedoilla lasku muodostuisi.

Jos uudelleenlasketun laskun loppusumma on nolla mutta alkuperäinen lasku oli nollaa suurempi, muodostetaan nollasummainen oikaisulasku alkuperäisen laskun mitätöimiseksi.

Oikaisulaskut muodostetaan oikaisuluonnos-tilassa. Oikaisulasku merkitään käsitellyksi valitsemalla oikaisun syy, kirjoittamalla mahdollinen muistiinpano, lisäämällä oikaisuun liittyvät liitteet (jos niitä on), ja painamalla merkitse siirretyksi -painiketta. Tämän jälkeen oikaisulasku siirtyy siirretty-tilaan, ja alkuperäinen lasku siirtyy oikaistu-tilaan.

Jos laskutusperusteisiin tulee uusia muutoksia jo siirretyn oikaisulaskun jälkeen, muodostetaan uusi oikaisulasku, joka korvaa edellisen. Jokaisella oikaisulaskulla on kasvava versionumero, jolla oikaisuketju on seurattavissa.

Oikaisulaskuja ei lähetetä laskutusjärjestelmään integraation kautta, vaan oikaisulaskut tulee käsitellä käsin. Suositeltavaa on hyvittää väärä lasku reskontrassa ja luoda kokonaan uusi lasku, mutta oikaisulaskut voi käsitellä myös luomalla asiakkaalla hyvitys/korotusrivejä, jolloin summan muutos otetaan huomioon seuraavissa laskuissa.

## Laskujen siirtäminen laskutukseen

[<img src="images/SiirraValitutLaskut.png" width="400"/>](images/SiirraValitutLaskut.png)

Laskujen siirtäminen tapahtuu dialogista, jossa valitaan laskun päivämäärä ja eräpäivä. Kunnan laskutusjärjestelmä voi kuitenkin yliajaa nämä päivämäärät omilla arvoillaan.

Siirrettäessä laskut numeroidaan juoksevasti. Lasku, jonka siirto integraatioon epäonnistuu, jää luonnokseksi. Jo siirretyt laskut voi tarvittaessa lähettää integraatioon uudelleen (Lähetä valitut laskut uudelleen), jos kunta on antanut siihen oikeuden, esimerkiksi jos ne eivät ole menneet laskutusjärjestelmään. Laskujen numerot eivät tällöin muutu.

## Laskujen täsmäytys

[<img src="images/LaskujenTasmaytys.png" width="800"/>](images/LaskujenTasmaytys.png)

- Tämä on alueittainen yhteenveto laskuista, jotka ovat Siirretty-tilassa ja joiden laskutuskausi on valittu kuukausi.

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

- korjauksista voi syntyä uusi maksupäätös; lähetetty lasku korjataan käsin laskutusjärjestelmään (ns. hyvityslasku liittyy erityisesti tähän) tai tehdään korjausrivejä

Takautuvat laskutusperustemuutokset käsitellään [oikaisulaskuilla](#oikaisulaskut).

## Laskutusprosessi

Talous-roolin henkilö käsittelee maksu- ja arvopäätöksiä (kuntakohtaisia eroja voi olla), joista muodostuu laskutettavat tiedot. Varhaiskasvatusmaksuun vaikuttavat perhekoko, perheen aikuisten ja lasten tulot sekä lapsen varhaiskasvatuksen palveluntarve.

Talous-välilehdellä olevasta laskut-kohdasta käyttäjä voi tarkastella laskuja eri tiloissa (luonnos, siirretään manuaalisesti, siirretty, oikaisuluonnos, oikaistu). Laskuluonnokset voidaan siirtää joko massana tai yksitellen ja ne siirtyvät seuraavaan tilaan. Laskutusaineisto lähtee integraatiossa kunnan talousjärjestelmään. Päämiehen laskuja voidaan tarkastella tarkemmin menemällä laskun tietoihin. Turvakiellollisten asiakkaiden laskut käsitellään kunnan prosessin mukaisesti.
