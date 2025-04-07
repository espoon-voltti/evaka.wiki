Linkity-integraatiossa työntekijöiden työvuorot siirretään Linkitystä eVakaan, ja reaaliaikaisen läsnäolon leimaukset eVakasta Linkityyn. Aktiivisena osapuolena on kummassakin tapauksessa eVakassa kerran yössä pyörähtävät ajastetut ajot. Linkityn käyttämä integraatioalusta tarjoaa REST-API:n, jota ajastetut ajot kutsuvat.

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