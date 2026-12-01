# Yleiskuvaus

Työaikaintegraatio on toteutettu kaksisuuntaisen integraation tarjoavana rajapintana, johon Titania järjestelmä tuo työaikasuunnitelmia ja hakee toteumia. Tietojen tuonti ja haku tehdään yksikkö kerrallaan.

## Työaikakirjaukset

Henkilökunnan työvuorosuunnitelmat siirretään Titaniasta eVakaan manuaalisesti työvuorosuunnittelijan toimesta. Työvuorosuunnitelmat näkyvät eVakan selaimessa henkilökunta-sivulla henkilön ylärivillä. Työvuorosuunnitelmaa ei voi muokata eVakassa. Työntekijän kirjautuessa ryhmään, eVaka aloittaa luomaan työtoteumaa. Mikäli sisään- tai uloskirjautumisessa on yli 5 minuutin poikkeama, eVaka kysyy syykoodia poikkemalle. Kunnilla voi olla erilaisia käytänteitä liittyen itse Titanian käyttöön.

Syykoodit ovat seuraavat:

- Läsnä - lasketaan käyttöasteeseen
- Ylityö - lasketaan käyttöasteeseen
- Perusteltu muutos - lasketaan käyttöasteeseen
- Työasia - ei lasketa käyttöasteeseen, mutta kerryttää työaikaa
- Koulutus - ei lasketa käyttöasteeseen, mutta kerryttää työaikaa
- Muu syy (oma) - ei lasketa käyttöasteeseen, mutta kerryttää työaikaa
- Muu syy (lapsi) - ei lasketa käyttöasteeseen, mutta kerryttää työaikaa 

Työaikaleimaukset haetaan eVakasta Titaniaan manuaalisesti Titanian toiminnanohjausliittymästä. Jos leimaus on enintään viiden minuutin päässä työvuoron alku- tai loppuajasta, Titaniaan välitetään työvuorosuunnitelman mukainen aika. Tämä viiden minuutin raja on ylläpidon säädettävissä, eikä sen muuttaminen vaikuta syykoodin kysymiseen. Sama raja on käytössä [[Linkity-integraatiossa|Linkity‐työvuorosuunniteluintegraatio]].

## Virheraportti

Titaniasta tuotu työvuorosuunnitelma tarkistetaan virheiden varalta. Jos virheitä löytyy, ne tallennetaan virheraporttiin, eikä työvuorosuunnitelmia tallenneta.
  
Tarkistettavat virheet:
  - Päällekkäiset vuorot – saman työntekijän kaksi vuoroa menevät päällekkäin. Raportilla näytetään molemmat vuorot.
  - Vuoro alkaa ja päättyy samaan aikaan – esimerkiksi 09:00–09:00.
  - Vuoro päättyy ennen alkua – esimerkiksi 15:00–14:00.
  
Virheraportilla näytetään jokainen työvuorosuunnitelmien tuontiyritys ja siinä havaitut virheet.

![Screenshot 2026-10-07](https://github.com/user-attachments/assets/894fcf61-fef8-4643-8284-67ce5b0e88a9)

Virheraportin rivit tyhjennetään ajastettuna ajona 30 päivää tuonnin jälkeen. Lisäksi yksittäinen rivi voidaan poistaa suoraan raportilta.


## Titania käyttöönotto

Titania on mahdollista integroida eVakaan HTTP-APIn avulla, jossa eVaka toimii serverinä ja Titania clientinä. Rajapinta on RESTillä ja käyttää JSON-koodattuja pyyntöjä ja vastauksia.

Integraatio koostuu kahdesta osasta:

* työaikatapahtumien (=henkilökunnan läsnäolosuunnitelmien) päivittäminen eVakaan
* leimattujen työaikatapahtumien (=henkilökunnan läsnäolojen) hakeminen eVakasta

Titania käyttää eVakassa juoksevaa työntekijän numeroa, jonka se tallentaa esim. EntraID:stä. Titaniassa pitää olla sama numero tulevalla työvuorosuunnitelmalla, jotta työvuorosuunnitelmat ja toteumat synkronoituvat oikein. 

### Autentikaatio
HTTP Basic autentikaatio käytössä: ```Authorization: Basic base64(user:pass)```

### Virheenkäsittely
HTTP-vastauksen tilakoodeja käytetään virheen ilmaisemiseen (taulukko englanniksi):


|HTTP status code|Description|
|----------------|-----------|
|400| Bad Request	Request body is incorrect, for example a required field is missing|
|401| Unauthorized	Authentication header is not provided or it is incorrect|
|403| Forbidden	Authentication header is correct but the user doesn't have valid permissions|
|404| Not Found	Request URL is incorrect|
|405| Method Not Allowed	Request method is incorrect, for example PUT was given but POST was expected|
|415| Unsupported Media Type	Request Content-Type header is incorrect, only application/json is supported|

### Titanian endpointit
#### Työaikatapahtumien päivitys (taulukko englanniksi)

PUT /api/internal/integration/titania/working-time-events

|Request|Response|
|-------|--------|
|[json schema](https://github.com/espoon-voltti/evaka/blob/955edcda7458e68d2c76da8068173b4511e77fff/service/src/test/resources/titania/schema/titania-update-request-input.schema.json)|	-|
|example|	{"message": "OK"}|

Esimerkki (kun käytetään lokaalia ympäristöä):

```
curl \
-u titania:titania \
-X PUT \
-H "Content-Type: application/json" \
-d @titania-update-request-valid-example-data.json \
http://localhost:9099/api/internal/integration/titania/working-time-events
```

Jos pyynnössä on työntekijänumero, jota ei löydy eVakasta, kyseisen työntekijän työvuorot ohitetaan ilman virhettä ja muiden työntekijöiden työvuorosuunnitelmat tallennetaan normaalisti. Myös tyhjän työntekijänumeron työvuorot ohitetaan, ja siitä kirjataan varoitus eVakan lokiin.
  
Virheet:
 - Tapahtuman päivämäärä on annetun ajanjakson ulkopuolella (400 Bad Request)
 - Pyyntö sisältää tapahtumapäivämäärän, joka on annetun ajanjakson ulkopuolella.
  
Esimerkki vastauksesta:
``` 
{
 "detail": [
  {
   "errorcode": "102",
   "message": "Event date 2019-06-12 is out of period (2020-01-01 - 2020-12-31)"
  }
 ],
 "faultactor": "/integration/titania/working-time-events",
 "faultcode": "Server",
 "faultstring": "multiple"
}
```
  
 - Virheelliset työvuorot (400 Bad Request)
 - Pyyntö sisältää päällekkäisiä vuoroja, vuoron joka alkaa ja päättyy samaan aikaan, tai vuoron joka päättyy ennen alkuaan. Yhtään työvuorosuunnitelmaa ei tallenneta.
  
Esimerkki vastauksesta:
```
{
 "detail": [
  {
   "errorcode": "103",
   "message": "Conflicting working time events found"
  }
 ],
 "faultactor": "/integration/titania/working-time-events",
 "faultcode": "Server",
 "faultstring": "multiple"
}
```

#### Nouda leimattuja työaikatapahtumia

POST /api/internal/integration/titania/stamped-working-time-events

|Request|Response|
|-------|--------|
|[json schema](https://github.com/espoon-voltti/evaka/blob/955edcda7458e68d2c76da8068173b4511e77fff/service/src/test/resources/titania/schema/titania-get-request-output.schema.json)|	-|
|example|	{"message": "OK"}|


Esimerkki (kun käytetään lokaalia ympäristöä):

```
curl \
-u titania:titania \
-X POST \
-H "Content-Type: application/json" \
-d @titania-get-request-valid-example-data.json \
http://localhost:9099/api/internal/integration/titania/stamped-working-time-events
```


### Ympäristömuuttujat / Spring propertyt

- `titaniaErrorsReport = true` Näytetään Titanian virheraportti - FeatureFlags
- `EVAKA_TITANIA_USERNAME` Titanian käyttäjänimi AWS Secure String
- `EVAKA_TITANIA_PASSWORD` Titanian salasana AWS Secure String
