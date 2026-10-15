# Uuden kunnan arkistointi-integraatio

Tämä sivu on tarkoitettu kunnille, integraatioalustojen toimittajille ja arkistojärjestelmien toimittajille, jotka suunnittelevat eVakan arkistointi-integraatiota. Sivulla kuvataan, millainen liitäntä on eVakan kannalta suositeltava, mitä kultakin osapuolelta tarvitaan ja mitä aiemmista toteutuksista on opittu.

Tekniset kuvaukset, esimerkkiviestit ja skeemaviittaukset nykyisistä liitännöistä ovat eVakan repossa hakemistossa [`docs/archival`](https://github.com/espoon-voltti/evaka/tree/master/docs/archival). Yleiskuvaus on sivulla [Arkistointi](Arkistointi).

## Lähtökohta: voiko valmista liitäntää käyttää?

eVakassa on valmiina kolme liitäntää: Espoon Särmä, Tampereen Frends-REST-liitäntä ja Tampereen seudun Tweb-SFTP-liitäntä. Nopein reitti on, että uuden kunnan integraatioalusta tai arkistojärjestelmä ottaa vastaan jonkin olemassa olevan viestimuodon sellaisenaan. Silloin eVakaan tarvitaan vain kuntakohtaiset asetukset ja tehtäväluokat. Ensimmäinen kysymys toimittajille on siis, voiko jonkin [esimerkkiviesteistä](https://github.com/espoon-voltti/evaka/tree/master/docs/archival) ottaa vastaan sellaisenaan.

## Suositeltu liitäntätapa: rajapinta, joka kuittaa vastaanoton

eVakan kannalta paras liitäntä

- ottaa vastaan yhden asiakirjan kerrallaan synkronisessa kutsussa (esim. REST), jossa ovat mukana metatiedot ja PDF
- palauttaa saman kutsun vastauksessa koneluettavan kuittauksen: onnistumisesta arkiston oma tunniste ja virheestä selkeä virhekoodi ja -viesti
- palauttaa virheen HTTP-virhekoodilla, kun vastaanotto epäonnistuu.

Jos integraatioalusta välittää kutsun arkistojärjestelmään, sen pitää odottaa arkistojärjestelmän vastaus ja palauttaa se eVakalle. Pelkkä tieto siitä, että integraatioalusta otti viestin vastaan, ei riitä.

Kuittaus on tärkeä, koska eVaka merkitsee asiakirjan arkistoiduksi vain onnistuneen viennin jälkeen. Kun merkintä perustuu arkiston omaan kuittaukseen, aineisto voidaan myöhemmin poistaa eVakasta ilman, että vientejä täsmäytetään käsin arkiston kanssa.

SFTP-tiedostosiirrossa eVaka saa tiedon vain siitä, että tiedosto kirjoitettiin palvelimelle. Myöhemmät virheet integraatioalustalla tai esim. arkiston validaatiossa eivät näy eVakalle. Ennen aineiston poistoa vientien onnistuminen pitää täsmäyttää käsin. Tämä malli on käytössä Nokiassa, Pirkkalassa ja Kangasalassa. Uusiin integraatioihin sitä ei suositella.

## Testaus

Integraatiota testataan toimittajan testiympäristössä, johon aineistoa voidaan siirtää sekä kehittäjän koneelta että eVakan staging-ympäristöstä. Testiympäristössä pitää olla eVakan kehitystiimin käytettävissä käyttöliittymä tai rajapinta, josta vietyjä asiakirjoja ja niiden metatietoja voi tarkastella.

## Ennakkovaatimukset ja vastuut

### Kunta

- Päätös siitä, mitkä asiakirjatyypit viedään arkistoon
- Päätös viiveajalle sen välillä kun asiakirja muuttuu eVakassa vain-luku tilaan ja arkistoon vientiin
- Nimetty arkistoasiantuntija, joka tarkistaa tehtäväluokat ja säilytysajat ja hyväksyy kenttäkartoituksen (mikä eVakan tieto menee mihinkin arkiston kenttään)
- Pedagogisten asiakirjapohjien arkistointimetatiedot täytettynä eVakan pääkäyttäjänäkymässä
- Hyväksymistestaaja, joka tarkastaa testiarkistoon viedyt asiakirjat
- Arvio vanhan aineiston määrästä ja päätös aloitusvolyymistä (toteutuneissa kunnissa 20 → 100 → 1000 asiakirjaa päivässä)

### Integraatioalusta (jos käytössä)

- Rajapinta, joka ottaa vastaan eVakan viestin ja muuntaa sen arkistojärjestelmän muotoon
- Arkistojärjestelmän kuittauksen (arkistotunniste tai virhe) palauttaminen eVakalle saman kutsun vastauksena
- Testi- ja tuotantoympäristöt, tunnukset ja verkkoyhteydet kehittäjän koneelta, eVakan staging-ympäristöstä ja tuotannosta
- Virheiden valvonta ja ilmoitukset integraatioalustan ja arkistojärjestelmän välillä
- Muunnoksen ylläpito, jos arkistojärjestelmän rajapinta muuttuu

### Arkistojärjestelmän toimittaja

- Vastaanottorajapinnan ja metatietoskeeman kuvaus
- Testiympäristö ja käyttöliittymä vietyjen asiakirjojen tarkasteluun (ks. Testaus)
- Synkroninen kuittaus jokaisesta vastaanotetusta asiakirjasta
- Tieto mahdollisista määrä- tai nopeusrajoituksista

### eVakan kehitys

- Kuntakohtainen liitäntä, konfiguraatio ja testit
- Tuki kenttäkartoitukseen: mitä tietoja eVakassa on saatavilla
- Testivientien ajo ja korjaukset testauksen perusteella
- Tuotantoon vienti ja päivärajan vaiheittainen nosto

## Toteutuneista integraatioista opittua

Aikaa veivät erityisesti

- metatietojen tarkennukset, jotka huomattiin vasta testauksessa (mm. laatijatiedon pakollisuus, asiakirjan tila otsikkoon, täydentävän varhaiskasvatuksen päätösten tehtäväluokka)
- testiympäristöjen ja tunnusten järjestäminen kolmen osapuolen välillä.

Työtä nopeuttavat

- kenttäkartoitus valmiiksi ennen kehityksen alkua olemassa olevien rajapintakuvausten, testiaineistojen pohjalta
- arkistojärjestelmän testiympäristö käytössä heti alusta
- yksittäisten asiakirjojen testivienti ennen ajastuksen käynnistämistä

## Kysymyksiä kunnalle ja toimittajille

1. Voiko integraatioalusta tai arkistojärjestelmä ottaa vastaan jonkin eVakan nykyisistä viesteistä sellaisenaan?
2. Palauttaako arkistojärjestelmä vastaanotetusta asiakirjasta arkistotunnisteen ja epäonnistuneesta virheilmoituksen, ja voiko integraatioalusta välittää ne eVakalle saman kutsun vastauksena?
3. Mitkä arkistojärjestelmän pakolliset metatiedot puuttuvat nykyisistä viesteistä?
4. Milloin testiympäristöt ovat käytettävissä?
5. Onko muita kuntia tulossa samaan arkistojärjestelmään, jotta muunnos voidaan tehdä yhteisenä?
6. Kuinka paljon vanhaa aineistoa odottaa vientiä, ja onko arkistojärjestelmällä päivittäisiä määrärajoja?
