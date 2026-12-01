Linkity-integraatiossa työntekijöiden työvuorot siirretään Linkitystä eVakaan, ja reaaliaikaisen läsnäolon leimaukset eVakasta Linkityyn. Aktiivisena osapuolena on kummassakin tapauksessa eVakassa kerran yössä pyörähtävät ajastetut ajot. Linkityn käyttämä integraatioalusta tarjoaa REST-API:n, jota ajastetut ajot kutsuvat. Integraatio on käytössä Espoossa, ja sen ajastetut ajot on toteutettu Espoon eVakaan.

# Käyttöönotto

Toimintojen avauksista pitää kytkeä päälle seuraavat toiminnot:

- Henkilökunnan reaaliaikainen läsnäolo
- Työvuoro­suunnittelu­integraatio

evaka-service tarvitsee seuraavat ympäristömuuttujat:

- `espoo.integration.linkity.url` kertoo Linkityn integraatioalustan juuripolun
- `espoo.integration.linkity.apikey` kertoo Linkityn tunnistautumiseen käyttämän avaimen arvon

Ajastettujen ajojen asetuksia voi säätää samoin kuin muita eVaka-ajastuksia, eli ympäristömuuttujilla:

- `espoo.job.plan_staff_attendance_plan_jobs.enabled`
- `espoo.job.plan_staff_attendance_plan_jobs.cron`
- `espoo.job.plan_staff_attendance_plan_jobs.retry_count`
- `espoo.job.send_staff_attendances_to_linkity.enabled`
- `espoo.job.send_staff_attendances_to_linkity.cron`
- `espoo.job.send_staff_attendances_to_linkity.retry_count`

# Linkity-rajapinta

## Yleistä

[Rajapinnan dokumentaatio](https://linkity-dev-agent.frendsapp.com/api/docs/index.html?urls.primaryName=Linkity%20eVaka%20API)

Integraatiossa henkilöiden tunnistamiseen käytetään Sarastia ID:tä. eVakassa se on tallennettu työntekijän `employeeNumber`-kenttään. Jos eVakan työntekijälle ei ole määritelty Sarastia ID:tä, hänelle ei haeta työvuoroja ja eikä hänen leimauksiaan lähetetä. Lisäksi työntekijän pitää olla luvitettuna yksikköön, jossa *Työvuoro­suunnittelu­integraatio*-niminen toimintojen avaus on kytkettynä.

## Työvuorojen haku

Työvuorot haetaan kerran yössä ajanjaksolle kuluvasta päivästä alkaen kuusi viikkoa eteenpäin. API palauttaa vastauksen synkronisesti, joten yksittäisen kutsun palauttaman tietomäärän ja Linkityn kuorman pitämiseksi kohtuullisena, yhdellä kutsulla haetaan kerrallaan viikon mittaisen jakson vuorot. Teknisesti `PlanStaffAttendancePlanJobs`-ajon vastuulla on käynnistää nämä viikkokohtaiset kuusi hakuajoa. API palauttaa aina kaikki pyydetyn aikavälin vuorot, joten eVakassa jo olemassa olevat vuorot voidaan korvata kokonaisuudessaan uusilla vuoroilla.

## Läsnäololeimausten lähetys

Läsnäololeimaukset lähetetään kerran yössä ajanjaksolle kuluvasta päivästä kuusi viikkoa taaksepäin. Kerralla lähetetään kaikki leimaukset, ei pelkästään uusia tai muuttuneita. Jos leimauksen alku- tai loppuaika on viiden minuutin sisällä työvuoron alku- tai loppuajasta, eVaka pyöristää ajan ja Linkityyn lähetetään työvuoron mukainen aika. API prosessoi leimaukset asynkronisesti, ja palauttaa 202-vastauksen kunhan leimaukset ovat syntaktisesti oikein. eVakaan asti ei tule tietoa, jos Linkityn pään myöhemmässä prosessoinnissa tulee vastaan virhetilanteita.

# Valvonta ja virhetilanteiden hallinta

Työvuorojen haun viikkokohtaiset ajot ja läsnäololeimausten lähetys yrittävät virhetilanteessa uudelleen viiden minuutin välein. Työvuorojen haun viikkokohtaiset ajot yrittävät uudelleen niin kauan, kunnes ajo onnistuu, tai koittaa hetki 24 tunnin päässä, jolloin on ajon seuraava ajastus. Läsnäololeimausten lähetystä yritetään oletuksena noin tunnin ajan. Työvuorojen haun viikkokohtaisissa ajoissa tapahtuva virhetilanne koskee vain kyseisen viikon ajoa, ja onnistuneiden viikkokohtaisten ajojen työvuorot luetaan sisään eVakaan.

Linkityn tuen sähköposti: support@linkity.net