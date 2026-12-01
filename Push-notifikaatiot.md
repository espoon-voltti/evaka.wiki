# Push-notifikaatiot

Push-notifikaatiot ovat käytössä työntekijöiden mobiilikäyttöliittymässä ("employee mobile" PWA) ja huoltajien eVakassa. Työntekijöiden notifikaatiot ilmoittavat tapahtumasta näyttäen vain otsikon – ei viestin sisältöä. Toiminto on kytkettävissä yksiköittäin toimintojen avauksella `PUSH_NOTIFICATIONS` ja laitekohtaisilla asetuksilla. Huoltajien push-ilmoituksista kerrotaan kohdassa [Huoltajien push-ilmoitukset](#huoltajien-push-ilmoitukset); muut kohdat koskevat työntekijöiden mobiilia.

## Huoltajien push-ilmoitukset

Huoltaja voi ottaa push-ilmoitukset käyttöön Omat tiedot -sivun Push-ilmoitukset-osiossa. Ilmoitukset otetaan käyttöön laitekohtaisesti, ja käytössä voi olla enintään 10 laitetta. Osiossa näkyvät laitteet, joilla ilmoitukset ovat käytössä, ja niille voi lähettää testi-ilmoituksen tai poistaa ilmoitukset käytöstä. Ilmoitukset voi ottaa käyttöön vain kotinäytölle lisätyssä eVakassa, joten eVaka lisätään ensin laitteen kotinäytölle (ohjeet ovat Omat tiedot -sivulla) ja ilmoitukset otetaan käyttöön kotinäytöltä avatussa eVakassa. Push-ilmoitukset ovat käytettävissä myös kevytkirjautuneena.

Push-ilmoituksia lähetetään samoista aiheista kuin sähköposti-ilmoituksia (ks. [[Sähköposti-ilmoitukset|Sähköposti‐ilmoitukset]]): viesteistä, kunnan yleisistä tiedotteista, päätöksistä, asiakirjoista, tulotietojen päivittämisen tarpeesta, kalenteritapahtumista, puuttuvista läsnäoloilmoituksista ja keskusteluajoista. Omat tiedot -sivun Ilmoitukset-osiossa huoltaja valitsee kullekin aiheelle erikseen, haluaako ilmoituksen sähköpostilla, push-ilmoituksena vai molemmilla. Valinta koskee kaikkia huoltajan laitteita.

Ilmoituksen sisältö:

- **Viesti**: lähettäjä (kiireellisessä viestissä alkuliite "Kiireellinen") sekä viestin otsikko ja sisällön alku. Arkaluontoisesta viestistä näytetään viestin otsikon ja sisällön sijaan teksti "Arkaluonteinen viesti". Ilmoitusta ei lähetetä, jos viesti on jo luettu tai lähettäjä on poistanut sen.
- **Muut ilmoitukset**: lyhyt otsikko (esim. "Uusi maksupäätös") ja tarkentavia tietoja, kuten lapsen nimi, yksikkö tai kalenteritapahtuman nimi ja kuvaus.

Ilmoitusta napauttamalla avautuu asiaa koskeva eVakan sivu. Jos sivu vaatii vahvan tunnistautumisen (esim. päätökset ja tulotiedot), huoltaja ohjataan ensin vahvaan tunnistautumiseen.

## Tapahtumakategoriat

Tuetut kategoriat (`PushNotificationCategory`):

- `RECEIVED_MESSAGE` – uusi lukematon ryhmäviesti
- `NEW_ABSENCE` – uusi poissaolomerkintä ryhmän lapselle
- `CALENDAR_EVENT_RESERVATION` – huoltaja varannut tai perunut keskusteluajan (vain yksikkölaitteet)

Käyttäjä valitsee kategoriat ja ryhmät, joista haluaa ilmoituksia. Henkilökohtaiset laitteet eivät voi valita `CALENDAR_EVENT_RESERVATION`-kategoriaa.

## Toteutuksen yleiskuva

- Web Push -standardin mukainen salattu payload (aes128gcm) ja VAPID-autentikointi.
- Payload-malli on yksinkertainen: lista `NotificationV1` -objekteja, joilla on yksi ominaisuus `title`.
- Asynkroninen lähetys `AsyncJob`-järjestelmällä.
- ACL tarkistaa oikeuden `RECEIVE_PUSH_NOTIFICATIONS` ennen lähettämistä.
- VAPID JWT -tokenit välimuistitetaan taulussa `vapid_jwt` (uusi token luodaan vain jos voimassa olevan jäljellä oleva aika < 1 h; uuden tokenin voimassaoloaika on 2 h 10 min, josta sitä käytetään 70 min).
- Tilaus poistetaan jos push-palvelu vastaa 404/410.

## Tilaus ja asetukset

Service Worker rekisteröidään polkuun `/employee/mobile/service-worker.js`. Luokka `PushNotifications` huolehtii luvasta, tilauksen luonnista ja päivityksestä. Selainpuolella vanhentumassa (< 7 päivää) oleva tilaus uusitaan.

REST-rajapinnat (mobiililaite-autentikoitu):

- GET `/employee-mobile/push-settings` – luetut kategoriat ja ryhmät
- PUT `/employee-mobile/push-settings` – asetusten päivitys (ACL-varmistus ryhmiin)
- POST `/employee-mobile/push-subscription` – tilauksen (endpoint + avaimet + mahdollinen expires) luonti/päivitys

## Tietokantataulut

- `mobile_device` – laite + valitut kategoriat (`push_notification_categories`)
- `mobile_device_push_subscription` – aktiivinen tilaus (endpoint, auth_secret, ecdh_key, expires)
- `mobile_device_push_group` – ryhmät, joista laite haluaa ilmoituksia
- `vapid_jwt` – voimassa olevien VAPID-tokenien välimuisti

## Lähetyslogiikka

1. Tapahtuma (viesti merkataan lähetetyksi, poissaolo samana päivänä, keskusteluaikavaraus) tuottaa `AsyncJob`-töitä.
2. AsyncJob hakee tilauksen ja tarkistaa ACL:n.
3. Haetaan tai päivitetään VAPID-token.
4. Luodaan salattu Web Push -viesti ja lähetetään. TTL on 1 päivä viesteille ja poissaoloille; keskusteluaikavarauksen TTL määräytyy varauksen loppuaikaan asti (rajattu 15 min – 5 päivään).
5. Jos push-palvelu vastaa 404/410, tilaus poistetaan.

## Tietoturva ja yksityisyys

- Otsikko ei sisällä arkaluontoista sisältöä (ei viestien tekstiä).
- Salattu sisältö ennen push-palvelua (standardi Web Push -salaus).
- VAPID varmistaa lähettäjän.
- ACL estää ryhmiin kuulumattomat laitteet.

## Selain- ja laitetuki

Toteutus on standardi Web Push + Service Worker, joten se toimii moderneissa selaimissa. eVakassa se on käytössä työntekijöiden mobiilikäyttöliittymässä ja huoltajien eVakassa.

## Ilmoitusten otsikkorakenne

- Viesti: `Uusi viesti ryhmälle {Ryhmän nimi} ({Lähettäjä})`  
  (Lähettäjä näytetään jos saatavilla)
- Poissaolo: `{Ryhmän nimi}: Uusi poissaolomerkintä`
- Keskusteluaika: `{Ryhmän nimi}: Huoltaja varannut/perunut keskusteluajan {pvm} klo {alku} - {loppu}`
