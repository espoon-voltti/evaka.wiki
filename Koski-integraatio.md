<!--
SPDX-FileCopyrightText: 2017-2020 City of Espoo

SPDX-License-Identifier: LGPL-2.1-or-later
-->
# Koski-integraatio eVakassa

## Yleistä Koski-integraatiosta

Opetushallituksen [Koski-tietovaranto](https://www.oph.fi/fi/palvelut/koski-tietovaranto) sisältää valtakunnallisia 
perusopetuksen, lukiokoulutuksen ja ammatillisen 
koulutuksen opintosuoritus- ja tutkintotietoja.

Koski-palvelu on avointa lähdekoodia, [katso Koski-palvelun tarkempi tekninen dokumentaatio tästä linkistä](https://koski.opintopolku.fi/koski/dokumentaatio).

eVakaan on toteutettu suora integraatio Koski-tietovarantoon, jolla esiopetuksen ja perusopetukseen valmistavan opetuksen opinto-oikeustiedot ja opintosuoritukset välitetään ajastetusti.

eVakan sisältämä tieto opinto-oikeuksista voi muuttua esi- ja valmistavan opetuksen piirissä olevien lasten tilanteen mukaisesti. 
Lapsi voi esimerkiksi siirtyä toiseen esiopetusyksikköön kesken esiopetuskauden. 
eVakaan on rakennettu logiikka, joka huolehtii jo lähetettyjen tietojen päivittämisestä automaattisesti.

## Integraation tekninen kuvaus

![Varda-integraation kuvaus](images/koski-integration.png)

Koski-integraatio eVakassa on osa [`evaka-service`](https://github.com/espoon-voltti/evaka/tree/master/service):ä, johon on toteutettu eVakan liiketoimintalogiikka.
Tiedot päivitetään eVakasta Koskeen kerran vuorokaudessa ajastetusti.

Ajastus on toteutettu AWS CloudWatch EventBridge Rulella, joka kutsuu Lambda-funktiota `evaka-scheduled-api-calls`. 
Tämä käynnistää asynkronisen tietojen päivitysoperaation `evaka-service`:ssä.

`evaka-service` tarjoaa REST-rajapinnan tietojen päivittämisen aloittamiseen. Rajapintaa kutsumalla `evaka-service`
hakee viimeisimmät Koskeen lähetettävät tiedot `evaka-db`-tietokannasta. Tiedot muutetaan Kosken haluamaan muotoon (ks. 
[tietomallien kuvaukset](https://koski.opintopolku.fi/koski/dokumentaatio/koski-oppija-schema.html)), jonka jälkeen ne lähetetään Koski-palvelun REST-rajapintaan.

## Tunnistautuminen ja palomuuriavaukset

`evaka-service` tunnistautuu Basic Authentication 
-menetelmällä Kosken tarjoamaa rajapintaa vasten.

eVakan ja Kosken välinen kommunikointi tapahtuu suojatun HTTPS/TLS-yhteyden yli. Koski ei pakota käyttämään tiettyä
TLS-versiota, mutta eVaka käyttää yhteydenottoihin vain TLSv1.2 tai uudempaa versiota. Yhteydenotto epäonnistuu, mikäli 
vastaanottaja yrittää tarjota vanhempaa versiota protokollasta.

eVakan ja Kosken välisessä kommunikaatiossa käytetään nimettyä sertifikaattia. eVaka ottaa tietoturvasyistä 
yhteyttä Koskeen käyttäen eVakan luotettujen sertifikaattien säilöön (trust store) erikseen tallennettua Kosken 
sertifikaattia.

Yhteydenottoja Koski-järjestelmään ei ole rajattu palomuurilla.
