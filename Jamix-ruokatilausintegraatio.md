# Yleiskuvaus
Ruokatilausintegraatio tekee läsnäolovarauksiin perustuvat ruokatilaukset käyttäen Jamix-rajapintaa. Tilaus tehdään maanantain ja tiistain välisenä yönä aina seuraavalle viikolle. Tilattavia ruokia ovat: aamupala, lounas, välipala, päivällinen ja iltapala.

# Ruokailijaraportti
Raportit osiosta löytyvä ruokailijaraportti näyttää päivä- ja yksikkökohtaisen ruokatilauksen. Jos lapsella on erityisruokavalio tai ruoan rakenne valittu, tämä näytetään raportissa omalla rivillään ja lisätietokentässä on lapsen nimi.
![image](https://github.com/espoon-voltti/evaka/assets/886091/91e98200-1ec2-4869-ae68-a54e268cc5b7)


# Tilauksen tekeminen Jamixiin
Kutakin Jamix asiakasnumeroa kohden haetaan tehdään yksi tilaus per päivä. Tilaukset tehdään kerran viikossa koko seuraavaksi viikoksi. Vakioasetus on tiistaisin klo 02:25. `ScheduledJob.SendJamixOrders` hakee tilausten async jobien ajastusta varten Jamix rajapinnasta asiakaslistauksen `GET https://fi.jamix.cloud/japi/pirnet/customers` jotta se voi muuttaa ryhmään tallennetun asiakasnumeron customerID-tunnisteeksi. `AsyncJob.SendJamixOrder` ottaa parametriksi tämän haetun Jamix asiakastunnisteen, eVaka tietokantaan tallennetun asiakasnumeron ja päivämäärän. Async job kutsuu `POST https://fi.jamix.cloud/japi/pirnet/mealorders`. On mahdollista, että tilauksen luonti ei onnistu ensimmäisellä yrityksellä, joten async jobissa on `retryCount = 3` ja `retryInterval = Duration.ofHours(1)`

# Läsnäolojen päättely
## Varhaiskasvatus sijoitus
Lapselle tehdään ruokatilaus jos tämä on läsnäolovarausten perusteella paikalla ruokailuaikaan. Jos lapsella ei ole eVakassa läsnäolovarausta tai poissaolomerkintää, tälle tilataan vakioruoat: aamupala, lounas ja välipala.

## Esiopetus tai valmistava opetus
Lapselle tilataan päiväkodin esiopetusaikana tarjottavat ruoat.

# Asetukset
* Ryhmäkohtainen Jamix asiakasnumero
* Päiväkodin ruokailuajat
* Päiväkodin aukiolopäivät
* Päiväkodin esiopetusaika
* Esiopetuksen toimintakaudet
* Lapsen erityisruokavalio ja ruoan rakenne

# Jamixista eVakaan synkronoitavat tiedot
`ScheduledJob.SyncJamixDiets` hakee 10 minuutin välein Jamix rajapinnasta:
* Ruokavalio lista
* Ruoan rakenne lista

Jos jokin käytössä oleva, eli lapselle valittu, ruokavalio poistetaan eVakasta, ruokavaliosyknronoinnin päätteeksi plänättävä `AsyncJob.SendSpecialDietNullificationWarningEmail` lähettää k.o. yksikön johtajalle sähköpostiviesti joka varoittaa erityisruokavaliotiedon nollaantumisesta.

# Feature-flagit
Asettamalla front-end feature flag `jamixIntegration` `false`ksi voidaan piilottaa henkilökuntanäkymästä kaikki ruokatilauksiin liittyvät osiot; esim. päiväkodin ruokailuajat, ruokalijaraportti ja lapsen ruokavalio.
# Ympäristömuuttujat / Spring propertyt
- `evaka.job.send_jamix_orders.enabled = true`
- `evaka.job.sync_jamix_diets.enabled = true`
- `evaka.integration.jamix.enabled = true`
- `evaka.integration.jamix.url`: Jamix-rajapinnan URL operaation nimeen asti, esim. `https://fi.jamix.cloud/japi/pirnet/`
- `evaka.integration.jamix.user`: HTTP Basic Auth -käyttäjätunnus
- `evaka.integration.jamix.password`: HTTP Basic Auth -salasana

# Kuntakohtainen kustomointi
Kullakin kunnalla käytetään eri versiota `MealTypeMapper`istä joka muuttaa ruokatyypin, esim. `MealType.LUNCH_PRESCHOOL`, Jamix-tilauksessa käytettäväksi mealID-tunnisteeksi. Käytettävän `MealTypeMapper`in voi asettaa kunnan Spring konfiguraatiossa.