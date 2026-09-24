<!--
SPDX-FileCopyrightText: 2017-2020 City of Espoo

SPDX-License-Identifier: LGPL-2.1-or-later
-->
# Varda-integraatio eVakassa

## Yleistä

Opetushallituksen hallinnoimaan [Varda-tietovarantoon](https://github.com/Opetushallitus/varda) kerätään tiedot varhaiskasvatuksessa olevista lapsista, toimipaikoista sekä henkilöstöstä. Tietoa voidaan hyödyntää niin kunnallisessa kuin valtakunnallisessa kehittämisessä ja päätöksenteossa. [Lisätietoja OPH:n Varda-sivuilta](https://www.oph.fi/fi/palvelut/varhaiskasvatuksen-tietovaranto-varda).

eVakan Varda-integraatio päivittää varhaiskasvatuksen piirissä olevien lasten, huoltajien ja
toimipisteiden tiedot Varda-tietovarantoon.

## Vardaan lähetettävät tiedot

### lapsen tiedot
|Varda-tietue| kenttä   |      Tiedon sijainti eVakassa      |
|------|----------|-------------|
|henkilo| henkilo_oid |  lapselle asetettu oph tunniste (oph_person_oid) |
|henkilo| henkilotunnus |    lapsen hetu   |
|lapsi|henkilo_oid| lapselle asetettu oph tunniste|
|lapsi|vakatoimija_oid| eVakaan asetettu oph tunniste|
|lapsi|oma_organisaatio_oid|PAOS: eVakaan asetettu oph tunniste|
|lapsi|paos_organisaatio_oid|PAOS: yksikön tietoihin asetettu Järjestäjän OID |
|lapsi|lahdejarjestelma|eVakaan asetettu lähdejärjestelmätunniste|
|varhaiskasvatuspaatos|toimipaikka_oid|palveluntarpeeseen liitetyn sijoituksen yksikön oph tunniste|
|varhaiskasvatuspaatos|alkamis_pvm|palveluntarpeen alkamispäivä|
|varhaiskasvatuspaatos|paattymis_pvm|palveluntarpeen päättymispäivä|
|varhaiskasvatuspaatos|hakemus_pvm|joko hakemuksen lähetyspäivä, luomispäivä tai 15 päivää ennen palveluntarpeen aloitusta|
|varhaiskasvatuspaatos|vuorohoito_kytkin|palveluntarpeen vuorohoitotieto|
|varhaiskasvatuspaatos|tilapainen_vaka_kytkin|päätellään palveluntarpeen tyypistä|
|varhaiskasvatuspaatos|tuntimaara_viikossa|palveluntarpeen tuntimäärä|
|varhaiskasvatuspaatos|paivittainen_vaka_kytkin|palveluntarpeen osaviikkoisuustieto|
|varhaiskasvatuspaatos|vuorohoito_kytkin|palveluntarpeen vuorohoitotieto|
|varhaiskasvatuspaatos|pikakasittely_kytkin|hakemukselta kiireellisyys-merkintä|
|varhaiskasvatuspaatos|jarjestamismuoto_koodi|palveluntarpeeseen liitetyn sijoituksen yksikön järjestämismuoto|
|varhaiskasvatussuhde|alkamis_pvm|palveluntarpeen alkamispäivä|
|varhaiskasvatussuhde|paattymis_pvm|palveluntarpeen päättymispäivä|
|varhaiskasvatussuhde|toimipaikka_oid|palveluntarpeeseen liitetyn sijoituksen yksikön oph tunniste|
|maksutiedot|huoltajat|talouden päätöksen päämies ja puoliso siltä osin kuin he ovat tiedon lähetyspäivänä eVakaan merkittyjä lapsen huoltajia. Maksuttomalla palveluntarpeella ilman päätöstä päämies ja puoliso otetaan eVakan perhesuhteista. Jos huoltajia ei ole, maksutietoa ei lähetetä|
|maksutiedot|alkamis_pvm|joko talouden päätöksen tai palveluntarpeen alkupäivä. Maksuttomalla palveluntarpeella ilman päätöstä jakso alkaa myös, kun päämies, puoliso tai perheen koko muuttuu|
|maksutiedot|paattymis_pvm|joko talouden päätöksen tai palveluntarpeen loppupäivä. Maksuttomalla palveluntarpeella ilman päätöstä jakso päättyy myös, kun päämies, puoliso tai perheen koko muuttuu|
|maksutiedot|maksun_peruste_koodi|yleinen maksuttomuus (MP01), jos palveluntarpeen maksukerroin on 0 ja lapsen maksu on 0 €; muuten osittainen maksuttomuus (MP02) 5-vuotiaiden sijoitustyypeille ja maksu (MP03) muille. Maksuttomasta palveluntarpeesta (maksukerroin 0) maksutieto lähetetään niiltä jaksoilta, joille ei ole lähetettyä talouden päätöstä|
|maksutiedot|asiakasmaksu / palveluseteli_arvo|talouden päätöksen lapsen lopullinen maksu / omavastuu ja palvelusetelin arvo. Yleisessä maksuttomuudessa molemmat 0|
|maksutiedot|perheen_koko|perheen koko talouden päätökseltä (päätöshetken tilanne). Maksuttomalla palveluntarpeella ilman päätöstä perheen koko lasketaan jakson eVakan perhesuhteista (päämies, puoliso ja heidän alaikäiset lapsensa) samalla tavalla kuin arvopäätöksille|

### Toimipaikan tiedot

|Varda-tietue| kenttä   |      Tiedon sijainti eVakassa      |
|------|----------|-------------|
|toimipaikka| lahdejarjestelma | eVakakohtainen asetus |
|toimipaikka| organisaatio_oid | toimipaikalle asetettu Oph tunniste|
|toimipaikka|vakajarjestaja|eVakakohtainen asetus|
|toimipaikka|yhteystiedot| yksikön yhteystiedot|
|toimipaikka|puhelinnumero| yksikölle merkityn johtajan puhelinnumero|
|toimipaikka|sahkopostiosoite|yksikölle merkityn johtajan sähköpostiosoite|
|toimipaikka|varhaiskasvatuspaikat|yksikön tietoihin merkitty kapasiteetti|
|toimipaikka|alkamis_pvm|yksikön aloituspäivämäärä|
|toimipaikka|paattymis_pvm|yksikön sulkemispäivämäärä|
|toimipaikka|kunta_koodi|eVaka-kohtainen asetus|
|toimipaikka|toiminnallinenpainotus_kytkin|asetetaan arvoon false|
|toimipaikka|kasvatusopillinen_jarjestelma_koodi|asetetaan arvoon kj98|
|toimipaikka|jarjestamismuoto_koodi|yksikön järjestämismuoto|
|toimipaikka|toimintamuoto_koodi|yksikön toimintamuoto|
|toimipaikka|toimintakieli_koodi|yksikön kielitieto|
|toimipaikka|kielipainotus_kytkin|asetetaan jos yksikölle on asetettu kielipainotus|

## Integraation tekninen kuvaus

![Varda-integraation kuvaus](images/varda_v4.drawio.png)

Varda-integraatio eVakassa on osa [`evaka-service`](https://github.com/espoon-voltti/evaka/tree/master/service):ä, johon on toteutettu eVakan liiketoimintalogiikka.

Tiedot päivitetään eVakasta Vardaan ajastetusti.

Ajastus on toteutettu evakan [`ScheduledJob`](https://github.com/espoon-voltti/evaka/blob/master/service/src/main/kotlin/fi/espoo/evaka/shared/job/ScheduledJobs.kt) - ajastuspalvelulla _VardaUpdateService_

### Tunnistautuminen ja palomuuri

Tietojen lähettämistä varten eVakan täytyy tunnistautua Varda-järjestelmään. `evaka-service` tunnistautuu Basic Authentication 
-menetelmällä Vardan tarjoamaa rajapintaa vasten. Tunnistautumisen yhteydessä Varda palauttaa API-avaimen (API key), jota hyödynnetään varsinaisessa tietojen lähettämisessä. API key on voimassa rajatun ajan ja eVaka hakee uuden 
avaimen päivittäin. API key säilytetään sovelluksen muistissa ajonaikaisesti, eikä sitä talleteta pysyvästi mihinkään.

eVakan ja Vardan välinen kommunikointi tapahtuu suojatun HTTPS/TLS-yhteyden yli. Varda ei pakota käyttämään tiettyä
TLS-versiota, mutta eVaka käyttää yhteydenottoihin vain TLSv1.2 tai uudempaa versiota. Yhteydenotto epäonnistuu, mikäli 
vastaanottava pää yrittää tarjota vanhempaa versiota protokollasta.

eVakan ja Vardan välisessä kommunikaatiossa käytetään nimettyä sertifikaattia. eVaka ottaa tietoturvasyistä 
yhteyttä Vardaan käyttäen eVakan luotettujen sertifikaattien säilöön (trust store) erikseen tallennettua Vardan 
sertifikaattia.

Yhteydenotot Varda-järjestelmään on rajattu palomuurilla.
Lähettävän järjestelmän (eVaka) IP-osoite tulee avata
Vardan palomuuriin.

### Tunnusten rotatointi

Tuotannon basic authentication -tunnukset voidaan rotatoida vaihtamalla Varda-palvelukäyttäjän salasana. Salasanan voi 
vaihtaa kaupungin Opintopolun pääkäyttäjä. Katso tarkemmat ohjeet [CSC:n dokumentaatiosta](https://confluence.csc.fi/pages/viewpage.action?pageId=78156789#Vardank%C3%A4ytt%C3%A4j%C3%A4hallinta-7.Varda-palveluk%C3%A4ytt%C3%A4j%C3%A4(vainintegraationylitietoasy%C3%B6tt%C3%A4v%C3%A4ttoimijat)). Käyttäjätunnus ja salasana -yhdistelmä enkoodataan Base64-menetelmällä ja päivitetään AWS Parameter Storen `/prod/evaka/varda/basic_auth` -avaimeen.

### Virhekoodisto

Varda käyttää virhekoodistoaan kuvaamaan eri virhetilanteita koneluettava(mma)ssa muodossa:

- QA: <https://virkailija.testiopintopolku.fi/varda/julkinen/koodistot/vardavirheviestit>
- Tuotanto: <https://virkailija.opintopolku.fi/varda/julkinen/koodistot/vardavirheviestit>