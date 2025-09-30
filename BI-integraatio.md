eVaka luo ja lähettää säännöllisesti Business Intelligence -raportin (BI). Raportti sisältää ison osan kaikesta eVakan tietotyypeistä ja kertyneestä datasta. 

## Lähetettävät tiedot

* Sijoitukset ja palveluntarpeet
* Poissaolot
* Hakemukset
* Tuen päätökset ja tukitoimet
* Talouden päätökset
* Pedagogiset dokumentit

Ajantasainen lista löytyy täältä: https://github.com/espoon-voltti/evaka/blob/49a40823ed02119d69d8f9b700a048df81d206e8/service/src/main/kotlin/fi/espoo/evaka/espoo/bi/EspooBiTable.kt#L7

## Tekninen toteutus

Ajastettu kutsu `EspooBiJob.sendBiTable`-funktioon luo kaikesta datasta yhden muistinvaraisen CSV-tiedoston ja lähettää sen http `text/csv` -tyyppisenä REST kutsuna BI-palveluun. Lokeille tulostetaan teksti `Sending BI CSV file <tiedoston nimi>`
