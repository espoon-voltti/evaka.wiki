# Johdanto

eVakassa on viestintäominaisuus, jonka avulla henkilökunta voi olla yhteydessä huoltajiin. Myös huoltajat voivat lähettää viestejä henkilökunnalle. Viestintä tapahtuu eVakan sisällä viestintätilien kautta — sähköposti-ilmoitukset ja työntekijöiden push-ilmoitukset ainoastaan kertovat uudesta viestistä, mutta eivät näytä viestin sisältöä. Huoltajan push-ilmoituksessa näkyy muun kuin arkaluontoisen viestin otsikko ja sisällön alku, ks. [Push-notifikaatiot](#push-notifikaatiot).

Työntekijöillä on käytössään erilaisia viestintätilejä roolinsa mukaan, ja huoltajilla on omat tilinsä viestintää varten. Lisäksi järjestelmässä on erityistilejä, joita käytetään esimerkiksi taloushallinnon, palveluohjauksen ja kuntatason viestintään.

## Viestintätilit

eVakassa on erilaisia viestintätilityyppejä. Työntekijä voi käyttää viestintätilejä roolinsa ja kuntakohtaisesti säädettävien oikeuksien mukaan:

- **Henkilökohtaiset tilit (PERSONAL)**: Yksittäisten työntekijöiden henkilökohtaiset tilit. Käytettävissä johtajilla, varhaiskasvatuksen erityisopettajilla ja varhaiskasvatussihteereillä. Tili otetaan käyttöön, kun työntekijä lisätään yksikön käyttäjäksi, ja se poistuu käytöstä, kun työntekijä poistetaan kaikista yksiköistä.
- **Ryhmätilit (GROUP)**: Päiväkotiryhmien tilit, joita ryhmän henkilökunta käyttää yhdessä. Ryhmätili luodaan automaattisesti ryhmän luonnin yhteydessä ja poistetaan, kun ryhmä poistetaan.
- **Kuntatili (MUNICIPAL)**: Kuntatason viestintätili, jota käytetään laajempaan tiedottamiseen. Järjestelmässä on yksi kuntatili.
- **Kuntalaistili (CITIZEN)**: Huoltajien ja sijaishuoltajien viestintätilit. Sijaishuoltajat rinnastetaan huoltajiin viestinnässä. Kuntalaistili luodaan automaattisesti, kun henkilö lisätään järjestelmään.
- **Palveluohjaustili (SERVICE_WORKER)**: Palveluohjauksen tili, jota käytetään hakemuksiin liittyvässä viestinnässä. Järjestelmässä on yksi palveluohjaustili.
- **Taloushallinnon tili (FINANCE)**: Taloushallinnon tili, jota käytetään laskutukseen liittyvässä viestinnässä. Järjestelmässä on yksi taloushallinnon tili.

## Viestien tyypit

eVakassa on kaksi pääasiallista viestityyppiä:

- **Tavallinen viesti (MESSAGE)**: Keskusteluviesti, johon vastaanottajat voivat vastata.
- **Tiedote (BULLETIN)**: Yksisuuntainen tiedote. Vain tiedotteen lähettäjä voi lisätä jatkoviestejä.

Lisäksi viesteihin voi lisätä seuraavia merkintöjä:

- **Kiireellinen (urgent)**: Viesti merkitään kiireelliseksi.
- **Arkaluontoinen (sensitive)**: Viesti sisältää arkaluontoista tietoa, jolloin sen lukemiseen vaaditaan vahva tunnistautuminen. Ks. [Arkaluontoiset viestit](#arkaluontoiset-viestit).

# Viestintä työntekijänä

## Viestien selaaminen

Työntekijä voi selata viestejä viestintätileittäin seuraavissa näkymissä:

- **Saapuneet viestit**: Kaikki saapuneet viestit aikajärjestyksessä.
- **Lähetetyt viestit**: Työntekijän lähettämät viestit aikajärjestyksessä.
- **Luonnokset**: Keskeneräiset viestit, joita ei ole vielä lähetetty.
- **Arkisto**: Arkistoidut viestit, jotka on siirretty pois saapuneet-kansiosta.
- **Johtajan/kunnan tiedotteet**: Kopiot tiedotteista, jotka on lähetetty alueelle, yksikölle tai ryhmälle.
- **Kansiot**: Palveluohjaus- ja taloushallintotileillä voi olla kansioita, joihin viestiketjuja voi siirtää tai joihin lähetetyt viestit voi ohjata suoraan lähetysvaiheessa.

Lisäksi työntekijä näkee lukemattomien viestien määrän jokaisella käyttämällään viestintätilillä.

## Viestin lähettäminen

Työntekijä voi lähettää viestejä seuraavilla tavoilla:

1. **Viesti yksittäiselle lapselle tai perheelle**:

   - Vastaanottajaksi valitaan lapsi, jolloin viesti menee kaikille huoltajille ja sijaishuoltajille.
   - Viestiin voi lisätä arkaluontoisuus-merkinnän, jos se lähetetään henkilökohtaiselta tililtä.

2. **Viesti ryhmälle**:

   - Vastaanottajaksi valitaan ryhmä, jolloin viesti menee kaikille ryhmän lasten huoltajille ja sijaishuoltajille.

3. **Viesti yksikölle**:

   - Vastaanottajaksi valitaan yksikkö, jolloin viesti menee kaikille yksikön lasten huoltajille.

4. **Viesti aloittaville lapsille**:

   - Vastaanottajaksi valitaan yksikössä tai ryhmässä aloittavat lapset, jolloin viesti menee kaikille heidän huoltajilleen.
   - Lapsi näkyy aloittavana heti kun hänellä on ryhmäsijoitus. Lapsen nimen perässä näytetään aloituspäivä ryhmässä.
   - Huoltaja pystyy vastaamaan viesteihin ryhmityksen tekemisestä alkaen, mutta uusien viestien lähettäminen on huoltajalle mahdollista vasta kaksi viikkoa ennen aloituspäivää.

5. **Tiedote**:

   - Lähetetään tiedote valitulle kohderyhmälle.
   - Tiedotteeseen ei voi vastata (paitsi lähettäjä itse voi lisätä jatkoviestejä).
   - Kun henkilökohtaiselta viestitililtä (johtaja, VEO ja vakasihteeri) tai kuntatililtä lähetetään tiedote alueelle, yksikölle tai ryhmälle, siitä menee kopio kohteena olevien ryhmien ryhmätileille sekä yksiköiden johtajille ja varhaiskasvatuksen erityisopettajille. Yksittäisille lapsille lähetetyistä tiedotteista ei tehdä kopioita.
   - Tiedotekopiot ovat vain luettavissa — niihin ei voi vastata.

6. **Vastaus viestiin**:
   - Vastataan aiempaan viestiin, jolloin muodostuu viestiketju.
   - Vastaanottajia voi rajata alkuperäisen viestin vastaanottajista, mutta uusia vastaanottajia ei voi lisätä.

Viestejä lähetettäessä vastaanottajia voi suodattaa esimerkiksi syntymävuoden, vuorohoidon tai sijoitustyypin perusteella. Ennen lähettämistä työntekijälle näytetään vastaanottajien lukumäärä, jotta kohderyhmän laajuuden voi tarkistaa.

### Tilikohtaiset lähettämissäännöt

| | Henkilökohtainen | Ryhmätili | Kuntatili | Palveluohjaus | Taloushallinto |
|---|---|---|---|---|---|
| Alue | Viestit ja tiedotteet | — | Tiedotteet | — | — |
| Yksikkö | Viestit ja tiedotteet | — | Tiedotteet | — | — |
| Ryhmä | Viestit ja tiedotteet | Viestit ja tiedotteet | — | — | — |
| Yksittäinen lapsi | Viestit ja tiedotteet | Viestit ja tiedotteet | — | — | — |
| Yksittäinen kuntalainen | — | — | — | Viestit (pakollinen) | Viestit (pakollinen) |
| Kiireellinen | Kyllä | Kyllä | — | — | — |
| Arkaluontoinen | Kyllä (yksi lapsi) | — | — | — | Kyllä (yksi kuntalainen) |

**Palveluohjaustilin** erityissäännöt:
- Viesti voidaan lähettää vain kuntalaisille, jotka ovat lähettäneet tietyn hakemuksen
- Jokaiseen viestiin on liitettävä hakemus
- Viesti tallentuu myös hakemuksen muistiinpanoksi
- Arkaluontoisia viestejä ei voi lähettää

**Taloushallintotilin** erityissäännöt:
- Viesti voidaan lähettää vain yhdelle kuntalaiselle kerrallaan

## Liitetiedostot

Työntekijät voivat liittää viesteihin tiedostoja, kuten pdf-tiedostoja tai kuvia.

Liitetiedostot lisätään ensin luonnosvaiheessa ja liitetään viestiin sen lähettämisen yhteydessä. Liitetiedostot säilyvät viestiketjuissa ja ovat tarkasteltavissa myöhemmin.

## Luonnokset

Työntekijä voi tallentaa viestiluonnoksia, joihin tallentuvat otsikko, sisältö, vastaanottajat, kiireellisyys- ja arkaluontoisuusmerkinnät sekä liitetiedostot. Luonnokset säilyvät tilillä, kunnes ne lähetetään tai poistetaan. Myös kasvattajan mobiili tukee luonnoksia.

## Lähetetyn viestin poistaminen (tietosuojapoisto)

Jos arkaluontoista tietoa sisältävä viesti on lähetetty vahingossa väärälle vastaanottajalle, viestin lähettänyttä tiliä käyttävä työntekijä voi poistaa viestin sisällön viestiketjun **Tietosuojapoisto**-painikkeella. Muut virheet korjataan lähettämällä uusi viesti.

- Poisto on mahdollista lähetyspäivänä ja seitsemänä sitä seuraavana päivänä. Kuntatilin viestejä ei voi poistaa.
- Poisto tehdään työntekijän selainkäyttöliittymässä, ei mobiilissa.
- Poisto koskee viestin kaikkia vastaanottajia. Vastaanottajalle näytetään viestin sisällön tilalla (ketjun ensimmäisen viestin kohdalla myös otsikon tilalla) ilmoitus siitä, että lähettäjä on poistanut viestin, eikä viestin liitteitä enää näytetä. Ilmoituksen teksti on kuntakohtaisesti muokattavissa.
- Lähettäjän näkymässä viesti näkyy poistettuna. Lähettäjä voi vielä avata poistetun viestin sisällön, ja avaamisesta jää lokitieto.
- Poistosta lähtee sähköposti-ilmoitus poistajalle, viestin kohteena olleiden yksiköiden johtajille sekä kunnan eVaka-tukeen. Jos kunnalle ei ole määritetty eVaka-tuen osoitetta, ilmoitus menee pääkäyttäjille. Tietosuojailmoituksen tekemiseksi otetaan yhteyttä kunnan eVaka-tukeen.

# Viestintä huoltajana

## Viestien selaaminen

Huoltaja näkee kaikki lähetetyt ja saapuneet viestit yhdessä näkymässä. Lisäksi huoltaja näkee lukemattomien viestien määrän. Huoltaja voi myös poistaa viestejä — poistetut viestit siirtyvät arkistoon, jota huoltaja ei pääse tarkastelemaan.

Arkaluontoiset viestit näkyvät vain, jos huoltaja on tunnistautunut vahvasti. Muussa tapauksessa näytetään ilmoitus, että viestin lukeminen vaatii vahvan tunnistautumisen.

## Viestin lähettäminen

Huoltaja voi lähettää viestejä seuraavilla tavoilla:

1. **Viesti lapsen ryhmälle tai henkilökunnalle**:

   - Vastaanottajaksi valitaan lapsi sekä lapsen ryhmä, yksikön johtaja tai molemmat. Muiden henkilökohtaisten tilien (esim. varhaiskasvatuksen erityisopettaja) viesteihin huoltaja voi vain vastata.
   - Jos viestiin valitaan useampi lapsi, lasten tulee olla samassa yksikössä.
   - Viestiin voi lisätä vastaanottajaksi myös lapsen toisen huoltajan.
   - Viestiin ei voi lisätä kiireellinen- tai arkaluontoisuus-merkintää.

2. **Vastaus viestiin**:

   - Vastataan aiempaan viestiin, jolloin muodostuu viestiketju.
   - Vastaanottajiksi voi valita vain alkuperäisen viestin vastaanottajat.

Huoltajat voivat liittää viesteihin tiedostoja vain, jos heillä on vuorohoidossa olevia lapsia seuraavan kahden viikon aikana.

### Huoltajan vastaamisen rajoitukset

- Arkaluontoiseen viestiin vastaaminen vaatii vahvan tunnistautumisen.
- Jos viestiketju liittyy hakemukseen, jonka tila on Paikka hylätty, Paikka vastaanotettu tai Poistettu käsittelystä, huoltaja ei voi vastata.
- Vastauksen vastaanottajien on oltava kelpaavia yhteystahoja viestiketjuun liittyvien lasten osalta.
- Viestiketjuun liittyvien lasten tulee olla samassa yksikössä.
- Kahta edellistä rajoitusta ei sovelleta hakemukseen liittyviin viestiketjuihin.
- Jos huoltajalla ei ole käsittelemättömiä tuloselvityksiä (tilassa Lähetetty tai Käsittelyssä), hän ei voi vastata viestiketjuihin, joissa taloushallinnon tili on vastaanottajana. Taloushallinnon tili näkyy vastausvaihtoehtona vain silloin, kun huoltajalla on vähintään yksi käsittelemätön tuloselvitys.

# Viestiketjut

## Viestiketjun liittyvät lapset

Jokaiseen viestiketjuun liitetään tieto siitä, keihin lapsiin viesti liittyy. Tätä käytetään lasten nimien näyttämiseen, huoltajien vastausoikeuksien tarkistamiseen ja viestien kohdistamiseen oikeille lapsille.

**Poikkeus**: Kuntatilin lähettämissä tiedotteissa ei liitetä lapsia viestiketjuihin, vaan kaikille vastaanottajille luodaan yksi yhteinen viestiketju.

## Viestiketjujen jakautuminen huoltajuuden mukaan

Kun työntekijä lähettää tavallisen viestin usealle lapselle, järjestelmä jakaa viestin erillisiin viestiketjuihin lasten huoltajuuden perusteella. Tiedotteisiin ei voi vastata, joten niitä ei jaeta huoltajuuden mukaan: jokainen vastaanottaja saa tiedotteesta oman viestiketjunsa, ja kuntatilin tiedotteet ovat yksi yhteinen ketju (ks. yllä).

Tavallisten viestien jakautuminen:

- Lapset, joilla on sama huoltajajoukko, kuuluvat samaan viestiketjuun.
- Lapset, joilla on eri huoltajat, saavat erilliset viestiketjut.
- Jos huoltajat menevät osittain päällekkäin (esim. yksi huoltaja on yhteinen), luodaan silti erilliset ketjut. Yhteinen huoltaja saa molemmat ketjut.
- Kaikki viestiketjut jakavat saman viestisisällön, mutta niihin voi vastata itsenäisesti.
- Huoltaja näkee vain omiin lapsiinsa liittyvät viestiketjut.

**Esimerkki:** Lapsi A:n huoltajat ovat [Henkilö1, Henkilö2] ja lapsi B:n huoltajat [Henkilö2, Henkilö3]. Järjestelmä luo kaksi viestiketjua: toinen lapsi A:lle (huoltajat 1 ja 2) ja toinen lapsi B:lle (huoltajat 2 ja 3). Henkilö2 saa molemmat ketjut, koska hän on molempien lasten huoltaja.

# Arkaluontoiset viestit

Arkaluontoisilla viesteillä on erityissääntöjä:

- **Kuka voi lähettää**: Henkilökohtaiselta tililtä voi lähettää arkaluontoisen viestin yhdelle lapselle (viesti menee kaikille lapsen huoltajille ja sijaishuoltajille). Taloushallinnon tililtä voi lähettää arkaluontoisen viestin yhdelle kuntalaiselle.
- **Lukeminen**: Vahvasti tunnistautunut huoltaja näkee viestin koko sisällön. Kevytkirjautuneelle huoltajalle näytetään vain lähettäjä, aikaleima ja lukematon-tila — sisältö ja otsikko piilotetaan, ja näytetään ilmoitus vahvan tunnistautumisen tarpeesta.
- **Vastaaminen**: Vain vahvasti tunnistautunut huoltaja voi vastata arkaluontoiseen viestiin.

# Poissaolotieto

Työntekijä voi asettaa itselleen poissaolojakson (esim. lomajakso). Kun huoltaja valitsee vastaanottajia uudelle viestille tai tarkastelee viestiketjun vastausnäkymää, poissaolotiedossa olevan työntekijän kohdalla näytetään ilmoitus poissaolosta ja sen ajanjaksosta. Tämä on informatiivista — se ei estä viestin lähettämistä.

# Ilmoitukset

## Sähköposti-ilmoitukset

Kun huoltaja saa uuden viestin eVakaan, järjestelmä lähettää siitä sähköposti-ilmoituksen. Ilmoituksessa ei näytetä viestin sisältöä, vaan kerrotaan lähettäjä ja kehotetaan kirjautumaan eVakaan lukemaan viesti. Viestin otsikko näytetään vain kuntatilin tiedotteista. Näin varmistetaan, että viestit huomataan. Työntekijöille ei lähetetä sähköposti-ilmoituksia uusista viesteistä.

Viesteihin liittyvät sähköposti-ilmoitustyypit ovat:
- **Viesti-ilmoitus**: Ilmoitus henkilökunnan lähettämästä viestistä tai yksikköjohtajan tiedotteesta.
- **Tiedoteilmoitus**: Ilmoitus kuntatason tiedotteesta.

Huoltaja voi muokata sähköposti-ilmoitusasetuksiaan Omat tiedot -sivulla. Viesti-ilmoitukset ja tiedoteilmoitukset ovat erikseen kytkettävissä päälle ja pois. Lisätietoja: [[Sähköposti-ilmoitukset|Sähköposti‐ilmoitukset]].

## Push-notifikaatiot

Push-notifikaatiot ovat käytössä työntekijöiden mobiilisovelluksessa. Kun ne on otettu käyttöön yksikössä (Mobiilinotifikaatiot-toimintoavaus), henkilökunta voi saada ilmoituksia uusista viesteistä ryhmissään. Työntekijöiden push-notifikaatioissa näytetään vain otsikko, ei viestin sisältöä.

Myös huoltaja voi ottaa push-ilmoitukset käyttöön laitteillaan Omat tiedot -sivulla, kun eVaka on lisätty laitteen kotinäytölle. Huoltajan ilmoituksessa näkyy lähettäjä (kiireellisessä viestissä alkuliitteellä "Kiireellinen") sekä viestin otsikko ja sisällön alku. Arkaluontoisesta viestistä näytetään lähettäjän nimen lisäksi vain teksti "Arkaluonteinen viesti". Viesti- ja tiedoteilmoitukset ovat erikseen kytkettävissä päälle ja pois samoin kuin sähköposti-ilmoitukset. Ilmoitusta ei lähetetä, jos viesti on jo luettu tai lähettäjä on poistanut sen.

Lisätietoja: [[Push-notifikaatiot]].

# Mobiilisovelluksen erityispiirteet

Mobiilisovelluksessa viestintätoiminnot ovat rajoitetumpia. Sovelluksessa voi:

- Selata viestejä (saapuneet, lähetetyt, luonnokset).
- Vastata viesteihin.
- Lähettää uusia viestejä rajatulle kohderyhmälle.

Sovelluksessa ei voi:

- Hallita viestikansioita.
- Käyttää kaikkia suodatusmahdollisuuksia.

Viestien lukemiseen ja kirjoittamiseen vaaditaan henkilökohtainen PIN-koodi. Vain ryhmään luvitettu henkilökunta voi lukea oman ryhmänsä viestejä (yksikönjohtajat näkevät kaikkien ryhmien viestit).

# Lukematon / luettu

Järjestelmä seuraa, onko viestiketjun osallistuja lukenut kunkin viestin. Käyttäjä voi merkitä viimeisimmän saapuneen viestin lukemattomaksi, jotta siihen voi palata myöhemmin.

# Käyttöoikeudet ja toimintojen avaukset

## Toimintojen avaukset

Viestintä edellyttää pääkäyttäjän tekemiä yksikökohtaisia toimintojen avauksia:
- **Viestintä**: Avaa viestinnän kuntalaisten ja yksikön välillä.
- **Mobiiliviestintä**: Avaa viestinnän mobiililaitteelle.
- **Mobiilinotifikaatiot**: Avaa push-ilmoitusten lähettämisen yksikön työntekijöiden mobiililaitteille. Huoltajien push-ilmoitukset eivät riipu tästä avauksesta.

Lisätietoja: [[Toimintojen avaukset]].

## Käyttöoikeudet

Viestintäoikeudet perustuvat käyttäjän rooliin ja viestintätilien käyttöoikeuksiin:

- Työntekijä voi käyttää vain niitä viestintätilejä, joihin hänellä on oikeus.
- **Ryhmätilit**: Ryhmään luvitettu henkilökunta näkee ryhmän viestit. Ryhmän viestit näkyvät alkaen noin viikkoa ennen ryhmään luvittamista. Yksikönjohtajat näkevät kaikki viestit ilman aikarajoitusta.
- **Henkilökohtaiset tilit**: Käytettävissä yksikkötason rooleilla (johtaja, erityisopettaja, varhaiskasvatussihteeri).
- **Kuntatili**: Vaatii Viestintä-järjestelmäroolin.
- **Palveluohjaustili**: Vaatii Palveluohjaus-järjestelmäroolin.
- **Taloushallinnon tili**: Vaatii Talous-järjestelmäroolin.
- Huoltaja näkee vain omiin lapsiinsa liittyvät viestit.
- Viestiketjun osallistujat voivat vastata vain siihen ketjuun, johon heidät on lisätty.
- Arkaluontoisten viestien lukemiseen vaaditaan vahva tunnistautuminen.
- Huoltaja voi viestiä vain lasten aktiivisiin tai pian alkaviin sijoituksiin liittyvien henkilöiden kanssa. Myös varasijoitukset otetaan huomioon.
- Käyttöoikeus deaktivoituu, jollei työntekijä käy eVakassa 56 päivään.

# Tekniset yksityiskohdat

## Viestien tallennus

Viestintäjärjestelmä käyttää seuraavia tietokantatauluja:

- `message_account`: Viestintätilit.
- `message_thread`: Viestiketjut.
- `message`: Yksittäiset viestit.
- `message_content`: Viestien sisältö.
- `message_recipients`: Viestien vastaanottajat.
- `message_thread_participant`: Viestiketjun osallistujat.
- `message_thread_folder`: Viestikansiot.
- `message_draft`: Viestiluonnokset.
- `message_thread_children`: Viestiketjuun liittyvät lapset.
- `attachment`: Liitetiedostot.

Viesteillä ja viestiketjuilla on erilliset taulut, koska sama viestisisältö voi olla useassa viestiketjussa. Viestien lähettäminen tapahtuu asynkronisesti AsyncJob-järjestelmän kautta, jotta järjestelmä toimii sujuvasti suurillakin vastaanottajamäärillä.

```mermaid
classDiagram
direction BT
class attachment {
   timestamp with time zone created
   timestamp with time zone updated
   text name
   text content_type
   uuid application_id
   text type
   timestamp with time zone received_at
   uuid income_statement_id
   uuid message_content_id
   uuid message_draft_id
   uuid pedagogical_document_id
   uuid uploaded_by
   uuid income_id
   uuid fee_alteration_id
   uuid invoice_id
   uuid id
}
class message {
   timestamp with time zone created
   timestamp with time zone updated
   text sender_name
   uuid content_id
   uuid replies_to
   uuid thread_id
   uuid sender_id
   timestamp with time zone sent_at
   text[] recipient_names
   uuid id
}
class message_account {
   timestamp with time zone created
   timestamp with time zone updated
   uuid daycare_group_id
   uuid employee_id
   uuid person_id
   boolean active
   message_account_type type
   uuid id
}
class message_content {
   timestamp with time zone created
   timestamp with time zone updated
   uuid author_id
   text content
   uuid id
}
class message_draft {
   timestamp with time zone created_at
   timestamp with time zone updated_at
   uuid account_id
   text title
   text content
   text[] recipient_names
   message_type type
   boolean urgent
   boolean sensitive
   timestamp with time zone modified_at
   jsonb recipients
   uuid id
}
class message_recipients {
   timestamp with time zone created
   timestamp with time zone updated
   uuid message_id
   uuid recipient_id
   timestamp with time zone read_at
   timestamp with time zone email_notification_sent_at
   uuid id
}
class message_thread {
   timestamp with time zone created
   timestamp with time zone updated
   message_type message_type
   text title
   boolean urgent
   boolean is_copy
   uuid application_id
   boolean sensitive
   uuid id
}
class message_thread_children {
   timestamp with time zone created
   timestamp with time zone updated
   uuid thread_id
   uuid child_id
   uuid id
}
class message_thread_folder {
   timestamp with time zone created
   timestamp with time zone updated
   text name
   uuid owner_id
   uuid id
}
class message_thread_participant {
   timestamp with time zone created
   timestamp with time zone updated
   uuid thread_id
   uuid participant_id
   timestamp with time zone last_message_timestamp
   timestamp with time zone last_received_timestamp
   timestamp with time zone last_sent_timestamp
   uuid folder_id
   uuid id
}

attachment  -->  message_content : message_content_id
attachment  -->  message_draft : message_draft_id
message  -->  message : replies_to
message  -->  message_account : sender_id
message  -->  message_content : content_id
message  -->  message_thread : thread_id
message_content  -->  message_account : author_id
message_draft  -->  message_account : account_id
message_recipients  -->  message : message_id
message_recipients  -->  message_account : recipient_id
message_thread_children  -->  message_thread : thread_id
message_thread_folder  -->  message_account : owner_id
message_thread_participant  -->  message_account : participant_id
message_thread_participant  -->  message_thread : thread_id
message_thread_participant  -->  message_thread_folder : folder_id
```
