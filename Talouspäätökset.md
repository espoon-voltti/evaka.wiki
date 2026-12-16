# Talouspäätöksiin vaikuttavat tiedot

## Perhe

- Perhetiedot: kotiosoite ja lapset saadaan pääasiassa automaattisesti DVV:ltä, MUTTA erityisesti tietoa samassa osoitteessa olevasta "ei-huoltajasta" ei saada. Puolisosuhteet eivät tule DVV:ltä: ne syntyvät hakemuksilta, tai työntekijä lisää ne (ks. [[Perhesuhteet]]).
- Perhetietoja muuttavat talous, päiväkoti ja palveluohjaus

Perhekokoon lasketaan päämies, mahdollinen puoliso ja alle 18-vuotiaat lapset. Perhekoon on oltava vähintään 2 (päämies + vähintään yksi lapsi).

Kun molemmat puolisot ovat eri lasten päämiehiä, perheet yhdistetään yhden päämiehen alle. Päämieheksi valitaan:

1. Se kumman alaisuudessa on enemmän lapsia
2. Tasatilanteessa se kumman nuorin lapsi on nuorempi
3. Muuten puoliso

### Kanssavelallinen

Puoliso on kanssavelallinen, jos hän on vähintään yhden päätöksellä olevan lapsen huoltaja tai päämies. Kanssavelallinen saa päätöksen samalla tavalla kuin päämies.

Puoliso voi olla päätöksellä ilman, että hän on kanssavelallinen. Esimerkiksi uusperheessä puolison tulot vaikuttavat maksuun, mutta jos hän ei ole minkään päätöksen lapsen huoltaja tai päämies, hän ei ole maksusta vastuussa eikä saa päätöstä.

Kanssavelallisuus lukitaan, kun päätöksen PDF-asiakirja luodaan. Näin päätöksen vastaanottajat vastaavat aina PDF:ssä näkyviä nimiä.

## Perheen tulotiedot

Kuntalainen toimittaa kaikkien perheen jäsenten tuloselvitykset, jotka käsitellään ja tulotiedot syötetään eVakaan käsin.

Tulotiedoille valitaan maksun peruste:

- **Huoltajan toimittamat tulotiedot** — varsinaiset tulotiedot, joiden perusteella maksu lasketaan
- **Huoltaja on suostunut korkeimpaan maksuluokkaan** — perhe hyväksyy enimmäismaksun ilmoittamatta tuloja
- **Puutteelliset tulotiedot** — tulotiedot ovat puutteelliset

Jos jonkun perheen aikuisen tulotiedot puuttuvat tai niiden maksun peruste on muu kuin huoltajan toimittamat tulotiedot, peritään enimmäismaksu.

## Sijoitus

Sijoitus syntyy käsitellyn hakemuksen perusteella. Talouspäätös edellyttää, että lapsi on sijoitettuna yksikköön jota laskutetaan eVakasta (maksupäätös) tai palveluseteliyksikköön (arvopäätös). Maksupäätös edellyttää lisäksi, että palveluntarpeen maksukerroin on suurempi kuin 0 (ks. [[Maksuton varhaiskasvatus|Maksuton-varhaiskasvatus]]).

Seuraavat sijoitustyypit eivät koskaan synnytä talouspäätöksiä: kerho, koululaisten vuorohoito ja tilapäiset sijoitukset.

## Palveluntarve

Palveluntarve kertoo lapsen hoitoajan laajuuden ja vaikuttaa maksun suuruuteen kerrointen kautta. Jos palveluntarvetta ei ole erikseen kirjattu, käytetään sijoitustyypin oletuspalveluntarvetta.

Palveluntarpeeseen liittyy:

- **Maksukerroin** (0–1): skaalaa maksua hoitotuntien mukaan (esim. osapäiväinen vs. kokopäiväinen)
- **Sopimuspäivät kuukaudessa** (valinnainen)
- Palvelusetelipäätöksiä varten lisäksi palvelusetelin arvo ja kerroin (erikseen alle 3-vuotiaille ja 3 vuotta täyttäneille)

## Alennukset, vapautukset ja korotukset

Lapselle voidaan kirjata lapsen sivun Alennukset, vapautukset ja korotukset -osiossa maksumuutoksia tietyille ajanjaksoille. Maksumuutoksen muutostyyppi on Alennus, Huojennus tai Korotus. Maksumuutos voi olla euromääräinen tai prosenttipohjainen. Maksumuutokset lasketaan perusmaksun päälle järjestyksessä — alennukset ja huojennukset pienentävät maksua, korotukset suurentavat. Maksu ei voi mennä alle nollan.

## Tukikerroin (arvopäätökset)

Arvopäätöksissä palvelusetelin arvoon voidaan soveltaa tukikerrointa, joka nostaa setelin arvoa erityistä tukea tarvitsevilla lapsilla. Oletusarvo on 1,0, mutta se voi olla suurempi (esim. 1,5 tai 3,0).

Kerroin luetaan kuntakohtaisen asetuksen mukaan joko lapsen tuen tiedoissa kirjatusta Tuen kertoimesta tai lapselle erikseen kirjatusta Palvelusetelikertoimesta.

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

### Luonnosten suodattaminen tuloselvitysten perusteella

Talouspäätösluonnosten hakunäkymässä voi käyttää "Ei avoimia tuloselvityksiä" -suodatinta. Suodatin näyttää vain sellaiset luonnokset, joiden perheessä ei ole käsittelyä odottavia tuloselvityksiä — näin käsittelijä voi keskittyä luonnoksiin, jotka voidaan vahvistaa ilman, että
tulotietojen päivittymistä tarvitsee jäädä odottamaan.

Avoimeksi tulkitaan tuloselvitys, jonka tila on:

- Lähetetty — kuntalaisen toimittama, ei vielä käsittelyssä
- Käsittelyssä — käsittelijällä työn alla

Käsitellyt tuloselvitykset eivät vaikuta suodattimeen.

Suodatin huomioi avoimen tuloselvityksen vain, jos sen voimassaolo osuu aikavälille, joka alkaa **14 kuukautta ennen päätöksen voimassaolon alkua** ja päättyy **päätöksen voimassaolon päättyessä**. Tämän ajanjakson ulkopuolella olevat avoimet tuloselvitykset eivät piilota luonnosta
hakutuloksista.

Tarkistus tehdään erikseen kunkin perheenjäsenen (päämies, mahdollinen puoliso ja päätöksen lapset) tuloselvityksistä: jos kenellä tahansa heistä on ajanjaksolle osuva avoin tuloselvitys, luonnos jätetään pois hakutuloksista.

Suodatin on käytettävissä sekä maksupäätösten että arvopäätösten luonnosnäkymässä.

### Maksun laskenta

Maksu lasketaan jokaiselle perheen lapselle erikseen:

1. **Perusmaksu**: `tulomaksuprosentti(perhekoko) × min(kokonaistulot − alaraja, yläraja − alaraja)`. Kokonaistulot = aikuisten tulot + kyseisen lapsen omat tulot (lapsen omat tulot vaikuttavat vain hänen omaan maksuunsa). Jos jonkun aikuisen tulotiedot puuttuvat tai niiden maksun peruste on muu kuin huoltajan toimittamat tulotiedot, peritään enimmäismaksu. Tulos pyöristetään kokonaisiin euroihin. Tulorajat ja tulomaksuprosentti määritetään [maksuasetuksissa](Talous#talouden-maksuasetukset) erikseen 2–6 hengen perheille. Tätä suuremmilla perheillä käytetään 6 hengen perheen arvoja, ja tulorajoja korotetaan jokaisesta lisähenkilöstä maksuasetuksissa määritellyllä summalla.
2. **Sisaralennus**: Lapset järjestetään syntymäajan mukaan nuorimmasta vanhimpaan (tasatilanteessa henkilötunnuksen ja tunnisteen mukaan). Nuorin lapsi maksaa täyden maksun. Toiseksi nuorin saa sisarusalennuksen ja kolmannesta lapsesta eteenpäin vielä suuremman alennuksen. Vain ne lapset, joilla on talouspäätöksen synnyttävä sijoitus kyseisellä ajanjaksolla, lasketaan mukaan järjestykseen.
3. **Palveluntarpeen kerroin**: maksu kerrotaan palveluntarpeen kertoimella.
4. **Vähimmäismaksutarkistus**: jos maksu jää alle pienimmän perittävän maksun, maksu nollautuu.
5. **Maksumuutokset**: alennukset, huojennukset ja korotukset lasketaan järjestyksessä. Maksu ei voi mennä alle nollan.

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
8. Muodostetaan kohdista 2-7 atomiset aikavälit ja kerätään jokaisesta maksuperustetietue (FeeBasis). Maksuperustetietue sisältää muiden tietojen kuten perhekoon lisäksi listan lapsimaksuperusteita (ChildFeeBasis). Niiden muodostamiseksi järjestetään perheen lapset iän mukaan (tasatilanteessa hetun ja id:n), poislukien ne, joille ei ole kohdan 4 sijoitustietoa, ja merkitään lapsen järjestysnumero lapsimaksuperusteeseen.
9. Muodostetaan jokaisesta edellisen kohdan maksuperustetietueesta varsinainen maksupäätös. Tässä lapsirivit muodostetaan lapsimaksuperusteista seuraavien kohtien 10-14 mukaisesti.
10. Mikäli sijoituksen päätöstyyppinä ei ole maksupäätös (esim. lapsi on palveluseteliyksikössä), ei muodosteta lapsiriviä. Huom: Sisarusalennusvaikutus säilyy koska lapsien järjestysnumerot tallennettiin aiemmin.
11. Lasketaan sisarusalennus lapsen järjestysnumeron perusteella. Alennusmäärät haetaan kohdan 7 tiedoista, tai jos niitä ei ole, niin kohdan 6 tiedoista.
12. Otetaan perusmaksu (baseFee) kohdan 7 tiedoista, tai lasketaan se kohdan 6 tiedoista perhekoon ja tulotietojen perusteella.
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

Palvelusetelien arvopäätökset ovat lapsikohtaisia. Ne koskevat lapsia, jotka on sijoitettu yksityiseen palveluseteliyksikköön. Arvopäätös kertoo palvelusetelin arvon, joka maksetaan palveluntuottajalle, sekä perheen omavastuuosuuden. Arvopäätös lähetetään päämiehelle ja hänen kanssavelalliselle puolisolleen.

Uusi palvelusetelin arvopäätösluonnos syntyy automaattisesti, jos

- H)uoltajat: huoltaja tai puoliso on muuttunut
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
| Ohitettu luonnos | Taloushenkilöstö on tietoisesti hylännyt luonnoksen (Ohita luonnos) — samansisältöistä luonnosta ei generoida uudelleen. Vain luonnoksen, jonka voimassaolo on jo alkanut, voi ohittaa, ja ohituksen voi kumota (Kumoa ohitus). |
| Lähdössä | Hyväksytty, jonossa automaattista Suomi.fi-lähetystä varten |
| Lähetetään manuaalisesti | Hyväksytty, vaatii manuaalisen toimituksen |
| Lähetetty | Toimitettu onnistuneesti |
| Mitätöity | Peruttu päällekkäisyyden ratkaisun seurauksena |

Voimassa olevia päätöksiä ovat tilassa Lähetetty, Lähdössä ja Lähetetään manuaalisesti olevat päätökset. Samalle päämiehelle (maksupäätös) tai lapselle (arvopäätös) voi olla vain yksi voimassa oleva päätös kullekin päivälle.

### Päätöksen tyypit

Sekä maksu- että arvopäätöksillä on tyyppi:

- **Tavallinen maksupäätös / arvopäätös, ei huojennusta** — normaali päätös
- **Huojennus hylätty** — huojennushakemus on hylätty
- **Osittainen huojennus hyväksytty** — huojennus on myönnetty osittain (ei käytössä kaikissa kunnissa)
- **Huojennus hyväksytty** — huojennus on myönnetty kokonaan

Tyyppiä voi muuttaa luonnos-tilassa.

### Hyväksyminen ja lähettäminen

1. Taloushenkilöstö tarkistaa luonnokset ja hyväksyy ne.
2. Järjestelmä tarkistaa päällekkäisyydet voimassa olevien päätösten kanssa (katso alla).
3. Tyhjät päätökset (ei lapsia maksupäätöksessä, setelin arvo 0 arvopäätöksessä) poistetaan lähettämisen sijaan.
4. Lähetystapa määräytyy seuraavasti:
   - Tavallinen päätös + yhteystiedot kunnossa → automaattinen lähetys Suomi.fi:n kautta
   - Tavallinen päätös + puuttuvat yhteystiedot → manuaalinen lähetys
   - Tavallinen päätös + päämiehellä turvakielto → automaattinen lähetys Suomi.fi:n kautta, jotta päätös tavoittaa hänet nopeasti
   - Huojennuspäätökset → manuaalinen lähetys
   - Henkilölle on merkitty pakollinen manuaalinen lähetys → manuaalinen lähetys
5. Päätökselle annetaan päätösnumero.
6. PDF-asiakirja luodaan. Samalla lukitaan, onko puoliso kanssavelallinen.
7. Päätös lähetetään Suomi.fi-viestinä päämiehelle ja kanssavelalliselle. Molemmat saavat saman PDF:n, ja päätöksen kielen määrää päämies.
   - Jos kanssavelalliselta puuttuu henkilötunnus, hänen kappaleensa jätetään lähettämättä. Päämiehen kappale lähtee normaalisti.
   - Jos kanssavelalliselta puuttuu osoite tai hänellä on turvakielto, käytetään oletusosoitetta.
   - Vain päämiehen tiedot ratkaisevat, lähteekö päätös Suomi.fi:n kautta vai manuaalisesti. Manuaalisesti lähetettävä päätös postitetaan molemmille.
8. Päämies ja kanssavelallinen saavat uudesta päätöksestä sähköposti- ja push-ilmoituksen omien ilmoitusasetustensa mukaan. Ilmoitukset lähtevät myös, kun manuaalisesti lähetettävä päätös merkitään lähetetyksi.

### Päätöksentekijä

Päätöksen PDF:n Päätöksentekijä-kohtaan tulostuva henkilö ratkeaa, kun päätös hyväksytään. Sama henkilö näkyy eVakassa päätöksen tiedoissa kohdassa Päätöksen käsittelijä. Järjestelmä käy säännöt läpi järjestyksessä ja käyttää ensimmäistä, joka täyttyy.

Maksupäätös:

1. Hyväksyjä valitsi päätöksentekijän hyväksymisen yhteydessä → valittu työntekijä.
2. Kunnalle on määritetty, että päätöksentekijänä käytetään aina yksikön talouspäätösten käsittelijää, ja yksikölle on asetettu käsittelijä → yksikön talouspäätösten käsittelijä.
3. Päätös on takautuva eli sen voimassaolo alkaa ennen hyväksymiskuukauden 1. päivää → hyväksyjä.
4. Päätös on tavallinen päätös (ei huojennuspäätös) ja yksikölle on asetettu talouspäätösten käsittelijä → yksikön talouspäätösten käsittelijä.
5. Muuten → hyväksyjä.

Arvopäätös:

1. Hyväksyjä valitsi päätöksentekijän hyväksymisen yhteydessä → valittu työntekijä.
2. Kunnalle on määritetty, että päätöksentekijänä käytetään aina yksikön talouspäätösten käsittelijää, ja yksikölle on asetettu käsittelijä → yksikön talouspäätösten käsittelijä.
3. Päätös on tavallinen päätös (ei huojennuspäätös) ja yksikölle on asetettu talouspäätösten käsittelijä → yksikön talouspäätösten käsittelijä.
4. Muuten → hyväksyjä.

Arvopäätöksessä takautuvuus ei vaikuta päätöksentekijään.

Sääntöjen tarkennukset:

- **Valinta hyväksymisen yhteydessä** (sääntö 1) ei ole käytössä kaikissa kunnissa. Kun se on käytössä, se koskee sekä maksu- että arvopäätöksiä.
  - Valittavana ovat työntekijät, joilla on Talous-rooli.
  - Jos valintaikkunassa jätetään oletus Yksikön tiedoissa asetettu päätöksentekijä, päätöksentekijä ratkeaa muiden sääntöjen mukaan.
  - Kun kerralla hyväksytään useita päätöksiä, valinta koskee niitä kaikkia.
- **Yksikkö** on maksupäätöksessä päätöksellä olevista lapsista nuorimman sijoitusyksikkö. Arvopäätöksessä se on päätöksen lapsen sijoitusyksikkö.
- **Yksikön talouspäätösten käsittelijä** asetetaan yksikön tiedoissa kentässä Talouspäätösten käsittelijä. Käsittelijän vaihtaminen ei muuta jo hyväksyttyjä päätöksiä.
- **Säännön 2 määritys** on kuntakohtainen, eikä sitä voi muuttaa käyttöliittymästä.

Osassa kunnista päätöspohja tulostaa huojennuspäätökseen näiden sijaan pääkäyttäjän Asetukset-sivulla määritetyn päätöksentekijän nimen ja tittelin. Jos kentät ovat tyhjät, päätöksentekijän nimi jää päätöksestä pois. eVakassa päätöksen tiedoissa näkyy silloinkin sääntöjen mukainen henkilö. Samoja asetuksia voidaan käyttää paikkapäätöksissä, ks. [[Päätökset]].

### Näkyvyys kuntalaiselle

Lähetetty päätös näkyy eVakan kuntalaisnäkymässä päämiehelle ja kanssavelalliselle, ja he voivat ladata sen PDF:n. Puoliso, joka ei ole kanssavelallinen, ei näe päätöstä, eikä häntä näytetä päätöksen kanssavelallisena.

Ennen kanssavelallisuuden lukitsemisen toteuttamista lähetetyt päätökset näkyvät puolisolle aina.

### Päällekkäisyyksien ratkaisu hyväksyttäessä

Hyväksyttäessä uusia päätöksiä järjestelmä ratkaisee päällekkäisyydet voimassa olevien päätösten kanssa.

**Päällekkäisyyksien tunnistaminen:**

- Maksupäätöksissä: aikavälit menevät päällekkäin ja jompikumpi aikuinen (päämies tai puoliso) esiintyy molemmissa päätöksissä
- Arvopäätöksissä: aikavälit menevät päällekkäin ja sama lapsi esiintyy molemmissa päätöksissä

**Lähetystä odottavien päätösten käsittely:**

- Maksupäätöksissä: jos päällekkäinen päätös odottaa vielä lähetystä, kyseisen päämiehen luonnoksia ei hyväksytä, vaan ne jäävät luonnoksiksi
- Arvopäätöksissä: jos päällekkäinen päätös odottaa vielä lähetystä, koko toiminto keskeytyy virheellä

**Jo lähetettyjen päätösten käsittely:**

Uudet luonnokset käsitellään aikajärjestyksessä (aikaisin ensin). Kukin uusi luonnos joko mitätöi tai lyhentää päällekkäisen lähetetyn päätöksen:

- **Mitätöinti**: jos uuden luonnoksen alkupäivä on sama tai aikaisempi kuin vanhan päätöksen alkupäivä
- **Lyhennys**: jos uuden luonnoksen alkupäivä on vanhan päätöksen alkupäivän jälkeen — vanhan päätöksen loppupäivä siirretään uuden alkupäivää edeltäväksi

Esimerkki: Voimassa oleva päätös kattaa 1.1.–31.12. Hyväksytään kaksi uutta luonnosta: 1.3.–30.6. ja 1.7.–31.12.

1. Käsitellään 1.3. luonnos: 1.3. > 1.1. → vanha päätös lyhennetään kattamaan 1.1.–28.2.
2. Käsitellään 1.7. luonnos: vanha päätös päättyy jo 28.2. → ei enää päällekkäisyyttä, ei muutosta.

### Takautuvat päätökset

Päätös on takautuva, jos sen voimassaolon alkupäivä on ennen lähetyskuukauden 1. päivää. Takautuvat päätökset löytyvät maksu- ja arvopäätösten listoilta Muuta huomioitavaa -kohdan Takautuva päätös -suodattimella. Takautuvuus vaikuttaa myös maksupäätöksen päätöksentekijään, ks. [Päätöksentekijä](#päätöksentekijä).

eVaka luo uusia luonnoksia automaattisesti kuntakohtaisesti määriteltyyn aikaisimpaan päivämäärään asti. Tämän rajoituksen voi ohittaa päämiehen "Luo takautuvia maksupäätösluonnoksia" ja "Luo takautuvia arvopäätösluonnoksia" -toiminnallisuuksien avulla. Yli viisi vuotta vanhoille ajanjaksoille luonnoksia ei luoda koskaan, ei myöskään takautuvasti.
