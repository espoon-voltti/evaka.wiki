# Yleiskuvaus
Ruokatilausintegraatio tekee läsnäolovarauksiin perustuvat ruokatilaukset käyttäen Nekku-rajapintaa. Mahdollisia tilattavia ruokia ovat: aamupala, lounas, välipala, päivällinen ja iltapala. Lisää tietoa kohdista `Tilauksen tekeminen Nekkuun` ja `Tilauksen tarkentaminen Nekkuun`. Tällä hetkellä iltapalaa ei tilata eVakan kautta, vaan manuaalisesti elintarvikkeina suoraan Nekku-järjestelmästä. Mahdollisuus laajentaa iltapalan tilaamista myös eVakan kautta on olemassa.

Ruoat tilataan läsnäolojen perusteella. Tarkemmat tiedot kohdasta 'Läsnäolojen päättely'.

![img_3.png](images/eVakaNekku.png)

# Tilauksen tekeminen Nekkuun
eVakaan asetetaan ryhmälle Nekku asiakasnumero. Tämä käynnistää ryhmälle tehtävän tilauksen.

Viikkotilaus tehdään 11 arkipäivää ennen, eli perjantaina aamuyöstä aina kahden viikon päähän. Tilaukset tehdään ryhmittäin ja asiakasnumeroittain perustuen lasten läsnäolotietoihin. Viikkotilaukset tehdään viikko kerrallaan. Tarkempi päättely kohdassa `Läsnäolojen päättely`.

# Tilauksen tarkentaminen Nekkuun

eVaka tekee kaksi erilaista tarkentavaa tilausta Nekkuun. Molemmat tarkentavat tilaukset tehdään ryhmäkohtaisesti. Tarkentavat tilaukset ovat päiväkohtaisia.

1) Ensimmäinen tarkentava tilaus tapahtuu neljä arkipäivää ennen toimituspäivää. Ensimmäinen tarkentava tilaus tehdään aamuyöstä klo 5.

2) Toinen tarkentava tilaus tapahtuu edellisenä arkipäivänä. Toinen tarkentava tilaus tehdään klo 9:30. Tällöin keittiö tietää, että mitä ruokia sulatetaan seuraavalle päivälle.

Halutessaan voidaan luopua toisesta tarkennustilauksesta, kääntämällä tarkennustilaus pois päältä `Ympäristömuuttujat / Spring propertyt`- kohdan ohjeiden mukaisesti.

# Erityisruokavalioiden tilaaminen
Koska Nekku rakentuu verkkokauppa-alustan päälle, siinä ei ole mitään yksikäsitteistä rajapintaa erityisruokavalioiden tilaamiseen. Sen sijaan se osaa kuvata eVakalle erityisruokavalioihin liittyvät kentät ja vaihtoehdot, jotka aterioiden tilaussivulla olisi niitä varten. Tämä data ei itsessään ole millään tavalla koneluettavaa, vaan sen perusteella kasataan käyttöliittymään dynaamisesti oikeanlaiset kentät Nekusta saatuine selitteineen. Niihin syötetyt arvot puolestaan tallennetaan muodossa, jossa Nekku haluaa ne tilauksen yhteydessä ottaa vastaan.

Erityisruokavalioiden tilauskenttien tiedot koostuvat kolmesta tasosta: erityisruokavalioista, niihin liittyvistä tilauslomakkeen kentistä ja kenttien mahdollisista arvoista. Tilauslomakkeen kentät voivat olla joko vapaatekstikenttiä, joihin ei liity ennakkoon määriteltyjä arvoja, tai sitten joukkoja checkboxeja, joiden mahdolliset arvot on lueteltu.

Kuvassa esimerkki lapsen sivulla olevista erityisruokavalio-tiedoista. Mukana myös tieto, syökö lapsi aamupalaa vaiko ei.

![img_1.png](images/NekkuErikoisruokavaliot.png) 

Huomaa että vaikka tätä kirjoittaessa Nekussa on olemassa vain yksi varhaiskasvatuksen erikoisruokavalio, ei ole teknistä estettä sille ettei niitä voisi olla useita. Tällöin käyttöliittymässä näkyvät kaikkien Nekun erikoisruokavalioiden tilauskentät, ja käytettävät optiot määrittyvät ateriakohtaisesti (esim. aamiainen erikoisruokavaliosta A ja lounas erikoisruokavaliosta B).

# Läsnäolojen päättely
## Varhaiskasvatus sijoitus
Lapselle tehdään ruokatilaus jos tämä on läsnäolovarausten perusteella paikalla ruokailuaikaan. Jos lapsella ei ole eVakassa läsnäolovarausta tai poissaolomerkintää, tälle tilataan vakioruoat: aamupala, lounas ja välipala.

## Esiopetus tai valmistava opetus
Lapselle tilataan päiväkodin esiopetusaikana tarjottavat ruoat.

# Tilausraportti
Tilausraportilla näkyy tiedot tehdyistä tilauksista Nekkuun. Tämä vastaa eVakan tekemiä Nekku-tilauksia.

Tilausraportilta päiväkodin johtaja ja henkilökunta tulee tarkastaa Nekkuun menneet tilaukset. Tilausraportilta voidaan myös ladata tilausraportti exceliin.
![img_2.png](images/NekkuTilausraportti.png)

Tilausraportille tulee myös tilausvirheet. Katso kohta `Yleisesti tunnetut virheet`

# eVakan Nekku asetukset
* Ryhmäkohtainen Nekku asiakasnumero
* Päiväkodin ruokailuajat
* Päiväkodin aukiolopäivät
* Päiväkodin esiopetusaika
* Esiopetuksen toimintakaudet
* Lapsen ruokavalio (Seka/Kasvis/Vegaani)
* Lapsen erityisruokavalio
* Lapsen "Syö aamupalaa"- tieto

# Nekku-järjestelmästä eVakaan synkronoitavat tiedot
eVaka hakee nämä tiedot 10 minuutin välein Nekku rajapinnasta.
* Erityisruokavaliot
* Asiakastiedot
* Tuotteet

## Nekku-järjestelmästä eVakaan synkronoitavat tiedot - Erityisruokavaliot
eVakan lapsen sivulle tuodaan Nekku-järjestelmästä erityisruokavaliovaihtoehdot. Näitä tietoja ylläpidetään Nekkussa ja jos niitä muutetaan, eli lisätään tai poistetaan, tulevat myös nuo tiedot muuttumaan. 

eVaka lähettää sähköpostia päiväkodin johtajalle, jos tiedot ovat muuttuneet Nekku-järjestelmässä siten, että lapselle aiemmin laitettu erityisruokavalio on poistunut. Tällöin päiväkodin johtaja osaa reagoida muutoksiin ja tarkastaa lapsen erityisruokavaliot.

Viestin sisältö:
- **Otsikko:** Muutoksia Nekku-allergiatietoihin
- **Viestin sisältö:** Seuraavilta lapsilta on poistunut allergiatietoja koska kyseinen kenttä on poistunut Nekusta. Tässä viestissä on lasten alkuperäiset allergiatiedot. Varmista että lasten tiedot päivitetään uusien Nekku-kenttien mukaisiksi. (Lapsien ID-tiedot, Erityisruokavalio) -tietopari.

## Nekku-järjestelmästä eVakaan synkronoitavat tiedot - Asiakastiedot
eVakaan ryhmän tietoihin tuodaan asiakasnumero. Asiakasnumeron syöttämisestä tarkemmat ohjeet kohdassa `Tilauksen tekeminen Nekkuun`. 

Asiakasnumeroita synkronoidaan eVakaan Nekku-järjestelmän rajapinnan kautta. Jos asiakasnumeron tieto muuttuu synkronoinnin yhteydessä, ilmoittaa eVaka siitä päiväkodin johtajalle sähköpostiviestillä.
Viestin sisältö:
- **Otsikko:** Muutoksia eVakassa Nekku-asiakasnumeroihin
- **Viestin sisältö:** Seuraavien ryhmien Nekku-asiakasnumerot on poistettu eVakasta asiakasnumeron Nekku-tietojen muuttumisen takia. Tarkista ryhmät: (Ryhmien nimet)

## Nekku-järjestelmästä eVakaan synkronoitavat tiedot - Tuotteet
eVakaan synkronoidaan tuotteita Nekku-järjestelmän rajapinnan kautta. Tuotteita ylläpidetään Nekku-järjestelmän taustajärjestelmässä Ceepoksessa. 

Tuotteiden tietojen perusteella tehdään tilaukset Nekkuun. 

Tuotteista pitää huomioida se, että tuotteilla on kolme erilaista tietoa syötettynä:
- Ruokatyyppi (meal_type)
- Ruoka-aika (meal_time) -- yhdellä tuotteella voi olla monia ruoka-aikoja, kuten (BREAKFAST, LUNCH, SNACK,...), jolloin tuote tilataan pakettina.
- Tieto onko erityisruokavaliotuote vaiko ei (options_id)

Näiden lisäksi tuotteet liitetään asiakasnumeroon liittyvään asiakastyyppiin. Tieto ei näy asiakastyypistä eVakassa mitenkään muuten kuin asikasnumeron tasolla. Näitä tietoja ylläpidetään Nekku-järjestelmässä. Jokaisessa asiakastyypissä, jotka yleensä viittaavat päiväkodin kokoluokkaan voi olla maksimissaan kuusi erityyppistä tuotetta, joilla on ruoka-aika (meal_time): aamupalaa(BREAKFAST), lounasta(LUNCH), välipalaa(SNACK), päivällistä(DINNER) tai iltapalaa(SUPPER). Tällä hetkellä iltapalatilauksia ei tehdä eVakan Nekku integraation kautta.

Näitä vaihtoehtoja ovat:
- Sekaruokavalio (meal_type = tyhjä, options_id = tyhjä),
- Sekaruokavalio erityisruokavaliotiedolla (meal_type = tyhjä, options_id = ei tyhjä)
- Kasvisruokavalio (meal_type = VEGETABLE, options_id = tyhjä)
- Kasviserityisruokavalio (meal_type = VEGETABLE, options_id = ei tyhjä)
- Vegaani ruokavalio (meal_type = VEGAN, options_id = tyhjä)
- Vegaani erityisruokavalio (meal_type = VEGETABLE, options_id = ei tyhjä)

(Kirjoitushetkellä 22.10.2025 Vegaani erityisruokavaliota ei ole määritelty Nekku-järjestelmään, joten näille ei tilata ruokaa)

# Retkipäivien vähennykset ruokatilauksiin

Päiväkodin kalenteriin voi lisätä retkipäiviä. Toiminnallisuutta ollaan laajennettu siten, että siihen voi lisätä tiedon ko. päivälle tiedon siitä, mitä aterioita ei tilata. eVaka tekee automaattisen vähennyksen valituille ruoille retkipäiväksi. HUOM! Jos retkipäivä syötetään viikkotilauksen jälkeen, kannattaa ko. päivälle tehdä `Manuaalinen tarkennustilaus`. 

![img_4.png](images/eVakaNekkuRetki.png)

# Manuaalinen tarkennustilaus

Ryhmälle, jolle on tallennettu Nekku-asiakasnumero, voidaan myös tehdä manuaalinen tilaus. Manuaalista tilausta voidaan käyttää, jos esim. varasijoitetaan lapsia toiseen ryhmään/yksikköön, ja halutaan tehdä tarkennustilaus Nekku-järjestelmään heti sijoitusten jälkeen. Toinen esimerkki voi olla sellainen, että tilausta ei olla onnistuttu tekemään esim. järjestelmäintegraation katkon takia. Tällöin kannattaa ajaa ryhmän tilaus manuaalisesti.

![img.png](images/eVakaNekkuManualOrder.png) 

Valitsemalla Nekku-tilaus ryhmältä, avautuu päiväkohtainen manuaalisen tarkennustilauksen mahdollisuus. Valitse päivä, jolle haluat manuaalisen tilauksen tehdä ja klikkaa Vahvista-nappia. Tämän jälkeen manuaalinen tarkennustilaus on mennyt Nekku-järjestelmään. Tilauksen voit tarkistaa `Tilausraportti`-kohdasta.

![img.png](images/eVakaNekkuManualOrder1.png)

# Yleisesti tunnetut virheet

Tilausraportille tulee päiväkohtaisesti tilaukset, mutta myös tilausvirheet. Alla on listattu yleisesti tunnettuja virheitä ja niiden korjausehdotuksia.

_Could not find any customer with given date: DATE groupId=GUID_
- Nekkuun ei ole määritetty yhtään asiakasta ryhmään syötetylle asiakasnumerolle kyseisellä tilauspäivällä. Ota yhteyttä Nekku-ylläpitäjään.
- Yleensä tällainen ongelma tulee, jos esim. yritetään tilata ruokaa viikonlopulle esim. jatketun yksikön päiväkodille.
- Voit saada myös samanlaisen virheen, jos eVakassa on päiväkodilla vahingossa jäänyt päälle "Vuorohoito on auki myös pyhäpäivinä" rasti, mutta tätä ei tarjota. Nekku asiakastyypin päivissä ei ole määriteltynä {WEEKDAYHOLIDAY}- tietoa ja eVaka yrittää tilata ruoan kyseiselle arkipäivälle ja tilaus epäonnistuu.

_Found too many Nekku Products from database with customertype=CUSTOMERTYPE optionsId= mealtype=VEGETABLE mealtime=BREAKFAST_
- Nekku "Customer type"-tiedossa on kaksi samanlaista tuoteriviä, eikä eVaka osaa päätellä kumman se valitsee
- Tuoterivillä pitää olla vain yksi esiintymä kombolla: meal_type, meal_time, options_id
- Voit hakea kaikki asiakastyyppiin sidotut tuotteet seuraavalla SQL lauseella: SELECT * FROM nekku_product WHERE 'CUSTOMERTYPE' = ANY(customer_types) ORDER BY meal_time;

_Failed to send meal order to Nekku: date=DATE, groupId=GUID,error=VIRHEILMOITUS_
- Nekkuun ei saada yhteyttä eVakan suunnalta. Ota yhteyttä Nekku-ylläpitäjään.

# Feature-flagit
Asettamalla front-end feature flag `nekkuIntegration` `true`ksi voidaan näyttää henkilökuntanäkymästä kaikki ruokatilauksiin liittyvät osiot; esim. päiväkodin ruokailuajat, ryhmän Nekku asiakasnumero, tilausraportti ja lapsen sivun ruokavalio ja "Syö aamupalaa"-tieto.

# Ympäristömuuttujat / Spring propertyt
- `evaka.job.send_nekku_orders.enabled = true` Tilataan Nekku tilaus 1 viikoksi kerrallaan
- `evaka.job.send_nekku_specify_orders.enabled = true` Tilataan tarkennustilaus neljä arkipäivää ennen
- `evaka.job.send_nekku_daily_orders.enabled = true` Tilataan tarkennustilaus edellisenä arkipäivänä
- `evaka.job.sync_nekku_customers.enabled = true` Synkataan Nekku asiakkaat eVakaan
- `evaka.job.sync_nekku_products.enabled = true` Synkataan Nekku tuotteet eVakaan
- `evaka.job.sync_nekku_special_diets.enabled = true` Synkataan Nekku erityisruokavaliot eVakaan
- `evaka.integration.nekku.enabled = true` Mahdollistetaan Nekku integraatio
- `evaka.integration.nekku.url`: Nekku-rajapinnan URL "...wp-json/wc-ceepos-nekku/v1/ asti"`
- `evaka.integration.nekku.apikey`: API Key
