# Täyttö- ja käyttöasteet

Täyttö- ja käyttöaste kuvaavat, kuinka täynnä yksikkö tai ryhmä on lasten suhteessa käytettävissä olevaan henkilökuntaan. Ne ovat keskeisiä kapasiteetin seurannan mittareita ja kertovat, täyttyvätkö lainsäädännön mukaiset suhdeluvut.

eVakassa erotetaan kaksi näkökulmaa samaan asiaan:

- **Täyttöaste** — suunniteltu tilanne sijoitusten ja henkilökunnan tarpeen perusteella. Vastaa kysymykseen "kuinka täynnä yksikkö on suunnitelman mukaan".
- **Käyttöaste** — toteutunut tilanne sijoitusten, poissaolojen ja henkilökunnan läsnäolojen perusteella. Vastaa kysymykseen "kuinka täynnä yksikkö oli toteumassa".

Sekä täyttö- että käyttöaste lasketaan samalla peruskaavalla; ero on siinä, mitkä lapset lasketaan mukaan ja mistä henkilökunnan määrä otetaan.

## Eri laskentatyypit

eVaka tuottaa neljä eri astetta:

| Tyyppi | Suomeksi | Tarkoitus | Lasketut lapset | Henkilökunnan määrä |
|---|---|---|---|---|
| Vahvistettu | täyttöaste | Tämänhetkinen vahvistettu tilanne | Vahvistetut sijoitukset | Henkilökunnan tarve (suunniteltu) |
| Suunniteltu | täyttöaste | Tulevaisuuden suunnitelma | Vahvistetut sijoitukset + sijoitussuunnitelmat | Henkilökunnan tarve (suunniteltu) |
| Hahmoteltu | täyttöaste | Käsittelyssä olevien hakemusten ja sijoitusten vaikutus | Vahvistetut sijoitukset + sijoitussuunnitelmat + sijoitusta odottavien hakemusten sijoitushahmotelmat | Henkilökunnan tarve (suunniteltu) |
| Toteutunut | käyttöaste | Mitä oikeasti tapahtui | Vahvistetut sijoitukset poistettuna poissaolopäivät ja muualla varasijoituksessa olleet päivät; lisättynä yksikköön tehdyt varasijoitukset | Toteutuneet henkilökunnan läsnäolot |

Hahmoteltu täyttöaste näkyy vain pääkäyttäjille ja palveluohjaukselle yksikön kalenterissa ja hakemusten työpöydällä. Sijoitussuunnitelmat ja -hahmotelmat vaikuttavat vain koko yksikön asteisiin — niissä ei ole vielä määritelty ryhmää, joten ryhmäkohtaista suunniteltua täyttöastetta ei voi muodostaa. Kun yksikön kalenterissa valitaan ryhmä, sen suunniteltu ja hahmoteltu täyttöaste ovat samat kuin vahvistettu.

## Peruskaava

Jokaiselle yksikön tai ryhmän aukiolopäivälle lasketaan:

```
prosentti = (lasten kertoimien summa) / (henkilökunnan määrä × 7) × 100
```

Nimittäjässä oleva luku **7** tarkoittaa, että yksi kokopäiväinen kasvatusvastuullinen aikuinen riittää seitsemälle "tavalliselle" yli 3-vuotiaalle, kokoaikaisessa varhaiskasvatuksessa olevalle lapselle, jolla ei ole tuen tarvetta. Tämä vastaa varhaiskasvatuslain mukaista suhdelukua.

Tulos pyöristetään yhden desimaalin tarkkuuteen. Jos päivänä ei ole yhtään henkilökuntaa, prosenttia ei voida laskea.

### Prosentin lisäksi

Prosentin rinnalla raportille tuotetaan päiväkohtaisesti:

- **Alle 3v** — alle 3-vuotiaiden lasten kertoimien summa
- **Yli 3v** — vähintään 3-vuotiaiden lasten kertoimien summa
- **Nuppiluku** — mukaan laskettujen sijoitusten lukumäärä. Yleensä se on lasten lukumäärä. Suunnitellussa ja hahmotellussa täyttöasteessa lapsi lasketaan kuitenkin kahdesti, jos hänellä on samassa yksikössä samalle päivälle sekä sijoitus että sijoitussuunnitelma tai sijoitushahmotelma.
- **Henkilökunnan määrä** — päivän henkilökuntalukema

Yksikön kalenterinäkymässä näkyvät vain minimi- ja maksimiprosentit valitulta aikaväliltä. Tarkemmat päiväkohtaiset tiedot näkyvät **Täyttö- ja käyttöasteet** -raportilla (yksikkö- ja ryhmätason variantit).

## Lapsen kerroin

Jokainen päivänä mukaan laskettava lapsi tuo laskentaan oman kertoimensa:

```
lapsen kerroin = tuen kerroin × ikä- ja sijoitusmuotokerroin
```

**Tuen kerroin** tulee lapsen voimassa olevasta tuen tarpeen tiedosta (oletuksena 1,0). Lapsi, jolla on tuen tarve, kuluttaa enemmän kapasiteettia.

**Ikä- ja sijoitusmuotokerroin** määräytyy seuraavasti:

1. Jos yksikkö on **perhepäivähoito** tai **ryhmäperhepäivähoito** → kerroin on aina **1,75**, riippumatta lapsen iästä tai palveluntarpeesta. Perhepäivähoidossa on oma suhdelukunsa, jossa yksi hoitaja vastaa noin neljästä lapsesta.
2. Muutoin jos lapsi on **alle 3-vuotias** kyseisenä päivänä → palveluntarpeen mukainen alle 3-vuotiaan kerroin.
3. Muutoin → palveluntarpeen mukainen yli 3-vuotiaan kerroin.

Lapsi on "alle 3-vuotias" jos päivä on ennen kolmatta syntymäpäivää.

Käyttöasteessa käytetään samalla logiikalla mutta palveluntarpeen toteumakertoimia. Tämä mahdollistaa esimerkiksi sen, että osa-aikaiselle palveluntarpeelle voi suunnittelussa ja toteumassa olla eri kerroin.

Kerroin saadaan lapsen voimassa olevasta **palveluntarpeesta**. Jos sijoituksella ei ole nimenomaista palveluntarvetta kyseiselle päivälle, käytetään sijoitusmuodon oletuspalveluntarpeen kertoimia. Sijoitussuunnitelmissa ja -hahmotelmissa ei ole palveluntarvetta, joten niille käytetään aina oletuspalveluntarpeen kertoimia.

### Useita kertoimia samana päivänä

Jos lapsi esiintyy yhden laskentakokonaisuuden sisällä useammassa kuin yhdessä sijoitusrivissä samalle päivälle (esim. siirtymäaikana päällekkäin oleva sijoitussuunnitelma), käytetään **suurinta** kerrointa. Kertoimien summaan kukin lapsi lasketaan korkeintaan kerran päivässä.

## Henkilökunnan määrä

### Suunnitelman mukainen (Vahvistettu, Suunniteltu, Hahmoteltu)

Suunnitellut asteet käyttävät ryhmän **Henkilökunnan tarve** -tietoja, jotka asetetaan yksikön ryhmäsivulta. Jokaisella merkinnällä on alkupäivä, valinnainen päättymispäivä ja desimaaliluku (esim. 2,5). Saman ryhmän merkinnät eivät voi olla päällekkäisiä — uutta merkintää lisättäessä edellinen päätetään automaattisesti edellisenä päivänä. Yksikön päiväkohtainen henkilökunnan määrä on kaikkien sen aktiivisten ryhmien summa.

### Toteutunut (käyttöaste)

Toteutuneessa käyttöasteessa henkilökunnan määrä lasketaan päivän aikana kirjatuista henkilökunnan läsnäoloista.

Jokaisen läsnäolokirjauksen vaikutus lasketaan kaavalla:

```
osuus = (työajan tunnit / 7,65) × mitoituskerroin / 7
```

jossa:

- **7,65** = täysi työpäivä tunteina (7 h 39 min)
- **mitoituskerroin** = henkilön kasvatusvastuullisuusarvo kyseiselle läsnäololle. Kasvatusvastuullinen aikuinen saa kertoimen **7**; ei-kasvatusvastuullinen (esim. avustaja) saa kertoimen **0**. Kerroin voi olla myös pysyvästi määritelty yksikön johtajan asettamana, jolloin sitä ei kysytä läsnäoloa aloitettaessa.
- jako luvulla **7** muuttaa lopputuloksen takaisin "henkilömääräksi": yksi kokopäiväinen kasvatusvastuullinen = 1,0 henkilöä.

Kaikkien päivän aikana kirjattujen läsnäolojen osuudet lasketaan yhteen. Jos päivältä ei löydy reaaliaikaisia läsnäolokirjauksia, käytetään tarvittaessa vanhaa päiväkohtaista lukumäärää.

Tarkempi kuvaus mitoituskertoimien määräytymisestä löytyy sivulta [[Henkilökunnan läsnäolot ja työvuorosuunnittelu]].

## Aukiolopäivät

Asteet lasketaan vain ryhmän aukiolopäiville. Päivä on ryhmälle aukiolopäivä kun:

- päivä on ryhmän voimassaoloajalla,
- viikonpäivä kuuluu yksikön toimintapäiviin (esim. ma–pe, tai vuorohoitoyksiköissä ma–su), ja
- päivä ei ole arkipyhä — paitsi jos yksikkö on vuorohoitoyksikkö, joka on auki arkipyhinä.

Suljettuina päivinä ryhmälle ei tuoteta lainkaan riviä raportille (ei edes nollaa).

Lisäksi jokainen mukaan laskettava lapsi täytyy olla "toiminnassa" kyseisenä päivänä. Lapsen toimintapäivät riippuvat hänen palveluntarpeensa ilta- ja vuorohoidosta (Ilta/Vuoro):

- **Ei**: yksikön toimintapäivät, ei arkipyhiä. Esimerkiksi jos yksikön toimintapäivät ovat ma–pe ja vuorohoidon toimintapäivät ma–su, lasta ei lasketa lauantain prosenttiin.
- **Kyllä**: yksikön vuorohoidon toimintapäivät. Arkipyhinä vain, jos vuorohoito on auki myös pyhäpäivinä.
- **Satunnainen**: kaikki päivät, joina ryhmä on auki.

Varasijoituksen ajalta käytetään varasijoitusyksikön toimintapäiviä. Tämä koskee kaikkia laskentatyyppejä, mutta sijoitussuunnitelmat ja -hahmotelmat lasketaan kaikille ryhmän aukiolopäiville.

## Toteutuneessa käyttöasteessa huomioidut erikoistilanteet

Seuraavat säännöt vaikuttavat siihen, lasketaanko lapsi käyttöasteeseen mukaan kyseisenä päivänä:

**Esiopetus- ja kerhotauot — vain käyttöaste.** Esiopetuksen ja valmistavan opetuksen sijoituksia ei lasketa esiopetuksen lukukauden opetustaukojen päiville. Kerhosijoituksia ei lasketa kerhojen lukukauden opetustaukojen päiville. Muut sijoitukset, kuten esiopetus tai valmistava opetus liittyvällä varhaiskasvatuksella ja esiopetuksen kerho, lasketaan myös taukojen ajalta. Täyttöasteissa taukoja ei huomioida, koska tauon ajaksi vapautuvaa paikkaa ei käytännössä voi täyttää.

**Varasijoitukset — vain käyttöaste.**
- Jos lapsi on ollut varasijoituksessa toisessa yksikössä, häntä ei lasketa lähtöyksikön käyttöasteeseen niiltä päiviltä.
- Vastaanottavan yksikön käyttöasteeseen lapsi lasketaan varasijoituksen kautta. Lapsen kerroin määräytyy edelleen hänen alkuperäisen sijoituksensa palveluntarpeen perusteella.

Suunnitelluissa asteissa varasijoitusta ei vähennetä lähtöyksiköstä — suunnittelukapasiteetti kuvaa kotiyksikön sijoitusta.

**Koko päivän poissaolot — vain käyttöaste.** Lapsi jätetään pois käyttöasteesta, jos hänelle on kirjattu poissaolot, jotka kattavat kaikki sijoitusmuodon vaatimat poissaolokategoriat. Esimerkiksi esiopetus + täydentävä -sijoituksessa lapsen pitää olla poissa sekä esiopetuksen että täydentävän osalta, jotta hän jää pois käyttöasteesta. Pelkkä toisen poissaolokirjaus ei riitä.

> **Huom:** Toteutunut käyttöaste lasketaan **sijoituksista ja poissaoloista**, ei lasten saapumis- ja lähtömerkinnöistä. Käytännössä henkilökunta kirjaa poissaolot päiväkohtaisessa kalenterissa sen mukaan, ketkä eivät tulleet, joten luku heijastaa "ketkä olivat paikalla tänään" -tietoa — mutta lasten todelliset saapumis- ja lähtöajat tai mahdollisesti unohtuneet poissaolomerkinnät eivät vaikuta tähän lukuun. Saapumis- ja lähtöaikoja käyttää vain yksikön kalenterin yhden päivän graafi (ks. Missä luvut näkyvät).

## Aikavälit ja koonnit

Päiväkohtaiset arvot kootaan **astekausiksi**: peräkkäiset päivät, joilla arvot ovat samat, yhdistetään yhdeksi riviksi. Raporteilla ja yksikkönäkymässä näytetään näin tiivistetyt aikajaksot sekä koko kysytyn jakson minimi- ja maksimiprosentti.

Käyttöasteessa kysytyn aikavälin loppu rajoitetaan aina kuluvaan päivään asti, koska tulevilta päiviltä ei ole vielä toteumatietoa.

## Sijoituspäätösten tukeminen (sijoitusehdotus)

Sijoituspäätöstä tehtäessä eVaka voi laskea, mikä olisi yksikön korkein suunniteltu täyttöaste seuraavan 3 ja 6 kuukauden aikana, jos kyseinen hakemus sijoitettaisiin yksikköön. Tämä auttaa sijoittajaa arvioimaan, mahtuuko lapsi yksikköön.

## Missä luvut näkyvät

- **Yksikön kalenteri (Yksiköt-sivu)** — Vahvistettu, Suunniteltu ja Toteutunut prosentti valitulta päivältä tai aikaväliltä (aikavälille myös Hahmoteltu pääkäyttäjille ja palveluohjaukselle), sekä graafi prosenttien kehityksestä. Korteissa näytetään vain minimi ja maksimi. Jos yksikössä on käytössä henkilökunnan reaaliaikainen läsnäolo ja valittuna on yksi päivä, kalenteri näyttää prosenttien sijaan päivän graafin: Toteuma lasten ja henkilökunnan kirjatuista läsnäoloista tai Suunnitelma lasten varauksista.
- **Täyttö- ja käyttöasteet -raportti (Raportit-sivu)** — yksikkö- ja ryhmätason kuukausittaiset päiväkohtaiset arvot mukaan lukien nuppiluku, alle/yli 3-vuotiaiden kertoimien summat ja henkilökunnan määrä. Yksiköille voi valita vahvistetun tai suunnitellun täyttöasteen tai käyttöasteen, ryhmille vahvistetun täyttöasteen tai käyttöasteen. Soveltuu historiaseurantaan; kuluvan päivän tarkasteluun käytetään yksikön kalenteria, joka antaa tuoreemman kuvan.
- **Palveluohjauksen työpöytä** — yksiköiden vahvistetun, suunnitellun ja hahmotellun täyttöasteen maksimi valitusta päivästä alkavalta kolmen kuukauden jaksolta. Näkyy pääkäyttäjille ja palveluohjaukselle. Ks. [[Hakemukset]].

## Käytetyt vakiot

| Vakio | Arvo | Tarkoitus |
|---|---|---|
| Suhdeluku | 7 | Lainsäädännön mukainen suhdeluku: yksi kasvatusvastuullinen aikuinen vastaa seitsemästä "tavallisesta" yli 3-vuotiaasta lapsesta. Käytetään sekä kaavan jakajana että kasvatusvastuullisen henkilön mitoituskertoimena. |
| Perhepäivähoidon lapsikerroin | 1,75 | Kiinteä kerroin perhepäivähoidossa ja ryhmäperhepäivähoidossa, joka korvaa ikä- ja palveluntarvekertoimet. |
| Työpäivän pituus | 7,65 h | Yksi täysi työpäivä tunneissa (7 h 39 min) henkilökunnan kapasiteetin normalisoinnissa. |
