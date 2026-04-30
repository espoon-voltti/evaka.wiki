## Yleiskuvaus
eVakan Aromi-integraatio on ruokapalveluintegraatio, jonka tavoitteena on toimittaa eVakassa merkittyjen ryhmien lasten läsnäoloennuste seuraavalle kolmelle viikolle Aromi-järjestelmän käyttöön. Erityisen huomattavaa Aromi-integraatiossa on, ettei eVaka itse hallinnoi tai käsittele erityisruokavalioita tai yksiköiden ruokailuaikoja, eikä muodosta suoraan varsinaisia ruokatilauksia. 

eVakan puolen integraation tehtävänä on toimittaa Aromille eVakan tilannekuva siitä, ketkä ovat paikalla ja mihin aikoihin päivästä ennustejaksolla. Ennusteita toimitetaan päivittäin, jotta eVakan jatkuvasti kehittyvä ja tarkentuva tieto läsnäoloista saataisiin päivitettyä vierivästi Aromin käyttöön aina siihen asti, kun ruokatilaukset on lyötävä lukkoon. Käytännössä kolmen viikon toimitusjakso ei kata lähetyspäivää seuraavaa kolmea vuorokautta, sillä ennusteen muutokset eivät enää ehtisi vaikuttaa ruokatilauksen muodostumiseen. Näin ollen toiminnallinen ennustejakso on käytännössä 18 päivää ja ulottuu 21 päivän päähän toimituspäivästä.

Aromin vastaanottava pää lukee lähetetyt läsnäolotiedot sisään järjestelmään, jonka jälkeen suoritettava erillinen ajo muodostaa näistä varsinaisia ruokatilauksia. Nämä tilaukset ovat nähtävissä ja myös muokattavissa yksiköiden omista ruokatilauskäyttöliittymistään Aromissa.

## Tekninen toiminta

### Valmistavat toimenpiteet

#### Vastuuyksikkökoodi

Aromi-ruokapalvelun piirissä toimivat eVakan ryhmät merkitään Aromista toimitetuilla vastuuyksikkökoodeilla. Tämä mahdollistaa tarkemman ruoan toimituspaikan jäsentelyn Aromin puolella eVakan ryhmän lapsille. Vastuuyksikkökoodi toimii myös läsnäoloennusteen poiminnan peruskriteerinä. Ennustetta laadittaessa tarkastellaan kaikkia lapsia, joilla on ryhmä- tai varasijoitus johonkin ryhmään, jolle on asetettu vastuuyksikkökoodi. Koodien syöttäminen tehdään pääkäyttäjäyhteistyönä manuaalisesti eVakan käyttöliittymän kautta. Syötetystä vastuuyksikkökoodin alusta ja lopusta poistetaan tallennuksen yhteydessä ylimääräiset välilyönnit arvojen syöttämisen vikasietoisuuden parantamiseksi.

#### Erikoisruokavaliolasten yhdistäminen eVaka tunnuksella

Koska erikoisruokavaliotietoja ei käsitellä eVakan puolella, tulee erikoisruokavaliota noudattavien lasten eVaka-tunnisteet yhdistää Aromin omiin ruokailijatunnisteisiin etukäteen. Tämä tapahtuu manuaalisesti järjestelmien pääkäyttäjien välisenä kommunikaationa, ja mahdolliset muutokset vaativat myös manuaalisia jatkotoimia uusien lasten tietojen yhdistämiseksi. Käytännössä Aromista on saatu erikoisruokavaliolasten lista, joka sisältää lapsen nimet, syntymäajan ja ruokailijatunnuksen. Tähän listaan on täydennetty nimen ja syntymäajan perusteella haettu lapsen eVaka-tunniste. Lapsen eVaka-tunniste lähetetään läsnäoloa vastaavalla CSV-rivillä yhdistämään lapsi mahdolliseen erikoisruokavalioon.

##### Esim. Tampere

```sql
CREATE EXTENSION pg_trgm;

CREATE TABLE aromi_ruokailijat_01_04_2025_paikalla
(
    AROMI_RUOKAILIJA_ID     TEXT,
    RUOKAILIJA_KOODI        TEXT,
    RUOKAILIJA_SUKUNIMI     TEXT,
    RUOKAILIJA_ETUNIMET     TEXT,
    RUOKAILIJA_SYNTYMAPAIVA TEXT,
    YASIAKAS_NIMI           TEXT,
    YASIAKAS_EVAKA          TEXT,
    RUOKAILIJARYHMA         TEXT,
    Alkaa                   TEXT,
    Loppuu                  TEXT,
    eVAKA_RUOKAILIJA_ID     TEXT
);

\copy aromi_ruokailijat_01_04_2025_paikalla FROM 'aromi_ruokailijat_01_04_2025_paikalla.csv' DELIMITER ',' CSV HEADER;

WITH aromi_ruokailijat_unique AS (SELECT DISTINCT AROMI_RUOKAILIJA_ID           AS RUOKAILIJA_ID,
                                                  trim(RUOKAILIJA_SUKUNIMI)     AS RUOKAILIJA_SUKUNIMI,
                                                  trim(RUOKAILIJA_ETUNIMET)     AS RUOKAILIJA_ETUNIMET,
                                                  RUOKAILIJA_SYNTYMAPAIVA::date AS RUOKAILIJA_SYNTYMAPAIVA
                                  FROM aromi_ruokailijat_01_04_2025_paikalla),
     aromi_ruokailijat_map AS (SELECT aromi.RUOKAILIJA_ID,
                                      aromi.RUOKAILIJA_SUKUNIMI,
                                      aromi.RUOKAILIJA_ETUNIMET,
                                      aromi.RUOKAILIJA_SYNTYMAPAIVA,
                                      array_remove(array_agg(coalesce(evaka.id, fuzzy.id)), NULL) AS evaka_person_ids
                               FROM aromi_ruokailijat_unique aromi
                                        LEFT JOIN public.person evaka
                                                  ON similarity(evaka.last_name, aromi.RUOKAILIJA_SUKUNIMI) >= 0.33 AND
                                                     (aromi.RUOKAILIJA_ETUNIMET = evaka.first_name OR
                                                      aromi.RUOKAILIJA_ETUNIMET = ANY
                                                      (regexp_split_to_array(evaka.first_name, ' '))) AND
                                                     evaka.date_of_birth = aromi.RUOKAILIJA_SYNTYMAPAIVA AND
                                                     evaka.duplicate_of IS NULL
                                        LEFT JOIN public.person fuzzy
                                                  ON evaka.id IS NULL AND
                                                     similarity(fuzzy.last_name, aromi.RUOKAILIJA_SUKUNIMI) >= 0.33 AND
                                                     word_similarity(aromi.RUOKAILIJA_ETUNIMET, fuzzy.first_name) >=
                                                     0.33 AND
                                                     fuzzy.date_of_birth = aromi.RUOKAILIJA_SYNTYMAPAIVA AND
                                                     fuzzy.duplicate_of IS NULL
                               GROUP BY aromi.RUOKAILIJA_ID,
                                        aromi.RUOKAILIJA_SUKUNIMI,
                                        aromi.RUOKAILIJA_ETUNIMET,
                                        aromi.RUOKAILIJA_SYNTYMAPAIVA)
UPDATE aromi_ruokailijat_01_04_2025_paikalla
SET eVAKA_RUOKAILIJA_ID = aromi_ruokailijat_map.evaka_person_ids[1]
FROM aromi_ruokailijat_map
WHERE aromi_ruokailijat_01_04_2025_paikalla.AROMI_RUOKAILIJA_ID = aromi_ruokailijat_map.RUOKAILIJA_ID
  AND array_length(aromi_ruokailijat_map.evaka_person_ids, 1) = 1;

\copy aromi_ruokailijat_01_04_2025_paikalla TO 'aromi_ruokailijat_01_04_2025_paikalla_taydennetty.csv' DELIMITER ',' CSV HEADER;
```

##### Esim. Espoo

Lasten syntymäajat eivät ole Aromissa oikein, joten niitä ei käytetä.

```sql
CREATE EXTENSION pg_trgm;

CREATE TABLE aromi_ruokailijat_paikalla
(
    AROMI_RUOKAILIJA_ID     TEXT,
    RUOKAILIJA_KOODI        TEXT,
    RUOKAILIJA_SUKUNIMI     TEXT,
    RUOKAILIJA_ETUNIMET     TEXT,
    RUOKAILIJA_SYNTYMAPAIVA TEXT,
    YASIAKAS_NIMI           TEXT,
    YASIAKAS_EVAKA          TEXT,
    RUOKAILIJARYHMA         TEXT,
    Alkaa                   TEXT,
    Loppuu                  TEXT,
    eVAKA_RUOKAILIJA_ID     TEXT
);

\copy aromi_ruokailijat_paikalla FROM 'aromi_ruokailijat_20260216.csv' DELIMITER ',' CSV HEADER;

UPDATE aromi_ruokailijat_paikalla
SET eVAKA_RUOKAILIJA_ID = aromi_ruokailijat_map.evaka_person_id
FROM (
    SELECT aromi.RUOKAILIJA_ID AS aromi_ruokailija_id, evaka.id AS evaka_person_id
    FROM (
        SELECT DISTINCT
            AROMI_RUOKAILIJA_ID AS RUOKAILIJA_ID,
            trim(RUOKAILIJA_SUKUNIMI) AS RUOKAILIJA_SUKUNIMI,
            trim(RUOKAILIJA_ETUNIMET) AS RUOKAILIJA_ETUNIMET,
            RUOKAILIJA_SYNTYMAPAIVA::date AS RUOKAILIJA_SYNTYMAPAIVA,
            YASIAKAS_NIMI
        FROM aromi_ruokailijat_paikalla
    ) aromi
    JOIN (
        SELECT p.id, p.first_name, p.last_name, u.name AS unit_name
        FROM person p
        JOIN placement pl ON pl.child_id = p.id
        JOIN daycare u ON u.id = pl.unit_id
        WHERE current_date BETWEEN pl.start_date AND pl.end_date
    ) evaka ON (
        lower(evaka.last_name) = lower(aromi.RUOKAILIJA_SUKUNIMI) AND
        lower((regexp_split_to_array(evaka.first_name, '\s+'))[1]) = lower((regexp_split_to_array(aromi.RUOKAILIJA_ETUNIMET, '\s+'))[1]) AND
        similarity(lower(evaka.unit_name), lower(aromi.YASIAKAS_NIMI)) >= 0.5
    )
) aromi_ruokailijat_map
WHERE aromi_ruokailijat_paikalla.AROMI_RUOKAILIJA_ID = aromi_ruokailijat_map.aromi_ruokailija_id;

\copy aromi_ruokailijat_paikalla TO 'aromi_ruokailijat_taydennetty.csv' DELIMITER ',' CSV HEADER;
```

### Rajapinta

#### CSV-tiedosto

CSV-tiedoston rivi vastaa lapsen päiväkohtaista läsnäolojaksoa jossakin vastuuyksikkökoodilla merkityssä ryhmässä. CSV-tiedostolla toimitetaan ainoastaan läsnäolorivejä ja poissaolo tarkoittaa vain rivin puuttumista aineistosta. Kaikki järjestelmän läsnäolot toimitetaan samassa CSV-tiedostossa. Mikäli läsnäolotietojen keräys ei tuota yhtään osumaa, ajo keskeytetään, eikä CSV-tiedostoa luoda.

Vastaanottava pää lukee CSV-tiedoston läpi ja päivittää Aromin paikallaolojaksoja löytämiensä rivien mukaan. Tämä tarkoittaa siis sitä, että muutosten välittymiseksi tulee muutosta koskevalle päivälle olla vähintään yksi rivi. Aromin päivitysten eheys siis vaatii, että jokaisen aineiston sisältämän päivän tilannekuva on ilmoitettu kokonaisena. Aromin minkään päivän paikallaolotietoja ei näin ollen esimerkiksi voi kokonaan poistaa eVaka-integraation välityksellä. Lähetetty tyhjä aineisto tuottaa virheen myös vastaanottopäässä.

CSV-tiedoston formaatti:
- merkistö: `ISO_8859_1`
- rivinvaihto: `CRLF`
- erotinmerkki: `;`
- ei otsikkoriviä, kenttien järjestyksellä merkitystä

CSV:n kentät ja mahdolliset kiinteät arvot:
- kiinteä tietuetunnus: `PKPOT`
- kiinteä ympäristötunnus: `EVAKA`
- vastuuyksikkökoodi = ryhmäkohtainen Aromin asiakkuustunniste
- hoitoontuloaika
  - datetime formaatissa: `yyyyMMddHHmm`
- huone, ei käytössä
- sukunimi
- etunimi
- syntymäaika
  - hetu-formaatti: `ddMMyy` + vuosisatamerkki
- ikä
  - formaatissa `yyy,mm` etunollilla
- ruokailijatunnus = lapsen UUID eVakassa
- projekti, ei käytössä
- tyhjää, ei käytössä
- tyhjää, ei käytössä
- informaatio lähettävästä järjestelmästä, tyhjää, ei käytössä
- päiväkotiryhmä = eVakan ryhmän nimi
- toimituspisteen nimi = eVakan ryhmän nimi
- hoidosta lähdön kellonaika
  - formaatissa `HH:mm`


#### Läsnäoloennusteen muodostaminen

eVakan ajastettu ajo `sendAromiOrders` käynnistää läsnäolotietojen keräämisen CSV-tiedoston muodostamista varten. Läsnäolojen kerääminen tehdään aina jollekin ulkoapäin ilmoitetulle ajanjaksolle. Oletuksena ajastetun ajon ajanjakso on `[(keräyspäivä + 3), (keräyspäivä + 21)]`, mutta kuitenkin niin, että jakson alkupäivä on aikaisintaan `19.5.2025`. Mikäli tällä logiikalla ei saada pääteltyä ehjää keräysjaksoa, ajo keskeytetään. 

Läsnäolotietoja kerätään käyttäen samoja perusteita, kuin eVakan muissakin läsnäoloa ennustavissa raporteissa ja integraatioissa, mutta koodipohja ja keräyslogiikka on irrallaan muusta toiminnallisuudesta. Kerääminen tarkistaa jokaisen jakson päivän vastuuyksikkökoodillisten ryhmien paikallaolevat lapset ja muodostaa kunkin lapsen päivittäisestä läsnäolojaksosta uuden rivin CSV-tiedostoon.

Rivi syntyy ensisijaisesti eVakasta löytyvästä varauksesta sen keston mukaisesti, mutta myös toissijaisesti oletettavan läsnäolon tapauksessa joko koko päivän mitalle, mikäli lapsella on vuorhoitoon oikeuttava palveluntarve tai aikavälille `00:00 - 17:00`, jos vuorohoitoon ei ole oikeutusta. Lapsi oletetaan läsnäolevaksi, mikäli (vara)sijoitusyksikkö järjestää kyseisenä päivänä lapsen palveluntarpeen mukaista toimintaa, eikä lapsi ole merkitty poissaolevaksi. Epäjatkuvan varauksen tilanteessa muodostetaan kullekin jakson osalle oma rivinsä.

Poikkeuksena varauksen mukaisille ajoille, lapsen lisätietoissa olevan `Syö aamiaista` -merkinnän ollessa negatiivinen, lapsen varauksista poistetaan ennen klo `10:00`:ä olevat osat. Näin ehkäistään turhien aamiaisten tilaaminen lapsille, joille aamiaistarve on kytketty pois päältä. Huomattavaa on, että tästä merkinnästä johtuen esim. `07:00 - 10:00` läsnäolevaksi merkitty lapsi muokataan aamiaisperusteella poissaolevaksi Aromi-integraation aineistoon, sillä tällä ei ole lainkaan ruokatilaustarvetta.

`Syö aamiaista` -merkintä löytyy lapsen lisätiedoista eVakan työntekijän web-käyttöliittymästä. Merkintää voivat muokata pääkäyttäjä, palveluohjaaja sekä lapsen sijoitusyksikön esimies, henkilöstö ja erityisopettaja. Käytännössä huoltaja ilmoittaa aamiaistarpeen päiväkotiin ja henkilökunta kirjaa tiedon eVakaan.

Vastaanottava pää ei käsittele tyhjiä aineistoja, joten mikäli eVakan ennusteeseen ei synny yhtään riviä, keskeytetään ajo ennen CSV:n muodostusta.

Läsnäolotietojen keruun toiminnan testaamiseksi, eVakan `Lapsikohtaiset läsnäoloajat` -raporttiin on pääkäyttäjäroolille lisätty mahdollisuus ladata myös Aromi-integraation keräämä raportin päivämäärävalinnan mukainen CSV-tiedosto. Raportin lataus on näkyvillä mikäli `aromiIntegration` feature flag on aktiivinen.

#### Tiedonsiirto

Rajapinnan tiedonsiirto toimii SFTP-yhteyden kautta. eVaka muodostaa kerätyistä lasten läsnäolotiedoista yhden CSV-tiedoston ja toimittaa sen ympäristöasetuksissa määriteltyyn SFTP-osoitteeseen ajastetun ajon aikana. Perustilanteessa kukin CSV-tiedoston rivi vastaa yhden lapsen läsnäoloa yhtenä päivänä, mutta eVakan epäjatkuvia varauksia voidaan myös ilmoittaa kahtena erillisenä rivinä, jolloin Aromiin muodostuu kahdesta jaksosta koostuva paikallolotieto.

Muodostunut tiedosto nimetään asetuksiin kirjatun nimeämiskäytänteen mukaisesti, ja siirretään asetusten mukaiselle SFTP-palvelimelle. Siirron hoitaa eVakan SFTP-client.

SFTP-yhteys muodostetaan SSH-protokollan yli. eVakan SFTP-client ei aseta eksplisiittisiä vaatimuksia salaus-, avaimenvaihto- tai MAC-algoritmeille, vaan nämä neuvotellaan yhteyden muodostuksen aikana SFTP-palvelimen kanssa. Käytännössä toteutuva algoritmi riippuu siitä, mitä Aromin SFTP-palvelin tarjoaa, sillä client ja palvelin neuvottelevat yhteyden alussa parhaan yhteisesti tuetun algoritmin. eVaka validoi SFTP-palvelimen identiteetin tarkistamalla palvelimen host keyn ympäristöasetuksissa ennalta määriteltyä julkista avainta vasten.

### Ajoitukset ja tausta-ajot

Päivittäisiä toimituksia hallinnoiva ajastettu ajo `sendAromiOrders` toimii oletuksena ajastuksella `JobSchedule.daily(LocalTime.of(0, 15))`  

### Toiminnan seuranta ja hälytykset

#### Lokitus

`sendAromiOrders`-ajon ja sen kutsuman `AromiService.sendOrders` / `SftpClient.put` -koodin lokirivit kirjoitetaan eVakan keskitettyyn lokitusjärjestelmään. Yhden onnistuneen ajon kirjoittamat lokirivit ovat:

- `Scheduled sending of Aromi attendance CSV started (<päivä>)`
- `Collecting Aromi attendance rows (<alku> - <loppu>)`
- `Aromi attendance rows collected (<rivien_lkm>), earliest attendance date <päivä>`
- `Sending Aromi attendance CSV <tiedostonimi> (<tavua>)`
- `Uploading <tiedostonimi> to <sftp-host>:<portti>`
- `Scheduled sending of Aromi attendance CSV completed`

Jokainen lokirivi sisältää automaattisesti aikaleiman, ympäristön, sovelluksen sekä jäljitystunnisteen, jonka avulla saman ajon kaikki rivit voidaan listata yhdellä haulla.

#### Uudelleenyritykset

Yksittäisen ajon epäonnistuminen ei välittömästi nosta hälytystä, vaan eVakan async-job-runner (`AsyncJobPool.runPendingJob`) ajaa ajon automaattisesti uudelleen. `sendAromiOrders` käyttää oletusarvoista uudelleenyritysten määrää (12), eli satunnaiset verkkohäikät tai SFTP-palvelimen hetkellinen tavoittamattomuus korjautuvat itsestään. Kunkin epäonnistuneen yrityksen yhteydessä lokiin syntyy rivi `Failed to run async job ...`, joka sisältää jobin nimen, tunnisteen, jäljellä olevien yritysten määrän ja koko stack tracen. Vasta kun kaikki yritykset on käytetty, ajo merkitään pysyvästi epäonnistuneeksi rivillä `Async job ... permanently failed (remainingAttempts=0)` – tämä on hälytysten varsinainen liipaisin.

`sendAromiOrders`-ajo lähettää joka kerta saman 21 päivän ennusteikkunan kokonaisuudessaan, joten yksittäisen vuorokauden ajon pysyväkään epäonnistuminen ei jätä päiviä toimittamatta, kunhan seuraavan vuorokauden ajo menee läpi ennen ennusteikkunan umpeutumista.

#### Hälytykset

eVakan keskitettyyn lokitukseen on konfiguroitu automaattiset valvojat, jotka tunnistavat async-ajojen virhetilanteet ja ohjaavat hälytykset eVakan ylläpitotiimille. Hälytys laukeaa sekä yksittäisestä pysyvästi epäonnistuneesta ajosta (kun kaikki uudelleenyritykset on käytetty) että saman ajon toistuvista epäonnistumisista pidemmällä aikavälillä. `sendAromiOrders`-ajo kuuluu samojen valvojien piiriin kaikkien muiden async-ajojen kanssa, eikä sille tarvita erillistä konfiguraatiota. Hälytysviesti sisältää aikaleiman, virheilmoituksen ja linkin täydelliseen lokiin, jonka kautta saman ajon kaikki lokirivit ovat tarkasteltavissa.

#### Aineiston sisällön todennus

CSV:n sisältö ei ole vapaamuotoista, vaan rakentuu koodiin lukitusta SQL-kyselystä ja kiinteästä, dokumentoidusta sarakejärjestyksestä (ks. yllä [CSV-tiedosto](#csv-tiedosto)). Toimituksessa ei ole henkilökohtaista käyttäjätunnusta – kyseessä on ajastettu palveluajo, jonka tekijänä toimii eVakan service-tili. eVaka keskeyttää ajon, mikäli läsnäolokeräys ei tuota yhtään riviä, eikä tällöin lähetä lainkaan tiedostoa.

eVaka ei säilytä lähetettyä CSV:tä omassa päässään: aineisto elää vain muistipuskurissa SFTP-siirron ajan, eikä lähetyshetken rivisisältöä ole jälkikäteen palautettavissa eVakasta. Saman keräyslogiikan tuottamaa CSV-aineistoa voidaan tarvittaessa tarkastella pääkäyttäjäroolilla `Lapsikohtaiset läsnäoloajat` -raportin Aromi-CSV-näkymästä (näkyvyys riippuu `aromiIntegration`-feature flagin tilasta). Raportti ajaa keräyksen valitulle päivämääräjaksolle nykyhetken kantatilanteen perusteella, joten kyseessä ei ole historiallinen tallenne aiemmin lähetetystä tiedostosta vaan integraation logiikan ja yksittäisten ryhmien/lasten kattavuuden todentamisen työkalu.

#### Toimituksen vastaanottajan varmennus

Tiedoston päätyminen muualle kuin sovittuun kohteeseen on rajattu pois useammalla mekanismilla.

SFTP-kohde on naulattu ympäristömuuttujaan `evaka.integration.aromi.sftp.host` eikä ole ajon aikana muutettavissa. Palvelimen identiteetti tarkistetaan ennalta tallennetuista host-avaimista (`evaka.integration.aromi.sftp.host_keys`); kohdepalvelimen vaihtuminen tai host-avaimen muuttuminen katkaisee yhteyden ennen tiedoston lähettämistä. Tiedoston polku ja nimi tulevat samasta konfiguraatiosta (`evaka.integration.aromi.file_pattern`), joten yksittäinen ajo ei voi sijoittaa tiedostoa muualle kuin sovittuun hakemistoon samalla palvelimella. SFTP-yhteys kulkee SSH-tunnelissa, jossa salaus, avaimenvaihto ja MAC neuvotellaan vahvimman yhteisesti tuetun algoritmin mukaan eVakan SFTP-clientin ja Aromin palvelimen välillä.

eVaka ei kirjoita CSV-tiedostoa missään vaiheessa levylle: aineisto muodostetaan `ByteArrayOutputStream`-puskuriin muistissa ja työnnetään sieltä suoraan SFTP-istuntoon. Tämän vuoksi eVakan päässä ei synny erillistä CSV-tiedoston poiston aikaleimaa – tiedostoa ei ole olemassa enää muistialueen vapauduttua ajon päätyttyä. Vastaanottavan pään säilytysajoista vastaa CGI.

### Asetukset

Käyttöliittymän feature flagit:
- `aromiIntegration` - kontrolloi:
  - vastuuyksikkökoodien näkyvyyttä ryhmille
  - vastuuyksikkökoodin näkymistä raakaraportilla
  - `Lapsikohtaiset läsnäoloajat` -raportin Aromi-CSV:n testausmahdollisuutta

Ympäristömuuttujat / Spring propertyt:
- `evaka.integration.aromi.enabled` - ajastetun toiminnallisuuden kytkin
- `evaka.integration.aromi.file_pattern` - CSV-tiedoston nimeämismalli kohteessa (esim. `"'upload/EVAKA'ddMMyyyy'.csv'"`)
- `evaka.integration.aromi.sftp.host` - SFTP host
- `evaka.integration.aromi.sftp.host_keys` - SFTP hostin julkiset avaimet
- `evaka.integration.aromi.sftp.username` - SFTP käyttäjänimi
- `evaka.integration.aromi.sftp.password` - SFTP salasana
- `evaka.integration.aromi.window_start_offset` - läsnäolotietojen poimintaikkunan alku suhteessa ajopäivään (päiviä)
- `evaka.integration.aromi.window_end_offset` - läsnäolotietojen poimintaikkunan loppu suhteessa ajopäivään (päiviä)
- `evaka.job.send_aromi_orders.enabled` - kontrolloi `sendAromiOrders` ajastettun tehtävän aktiivisuuden