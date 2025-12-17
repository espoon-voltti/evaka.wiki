# Varda kehitysohjeet

[Varda -järjestelmätoimittajaohjeet](https://wiki.eduuni.fi/spaces/ophPPK/pages/266411291/Ohjeet+j%C3%A4rjestelm%C3%A4toimittajille)

Varda integraation toteutus on `VardaUpdateService` -luokassa joka päivittää yksiköiden ja lapsen tiedot Vardaan [vardan rajapintaa](https://virkailija.testiopintopolku.fi/varda/julkinen/swagger) vasten.

## Perusasetukset

Ympäristömuuttujiin `evaka.oph.organizer_oid`, `evaka.oph.municipality_code` ja `evaka.oph.organizer_id` lisätään Vardalta saadut kunnan varda-organisoijatunnisteet.

Vardaan viedään niiden lasten tiedot, jotka on sijoitettuina yksiköihin joiden asetuksista on valittu "Yksikön lasten tiedot lähetetään Vardaan". Vardaan viedään niiden yksiköiden tiedot joiden asetuksista on valittu "Yksikön tiedot viedään vardaan".

## Vaadittavat käyttöönoton esitoimet jos Vardasta löytyy muualta vietyä dataa

Jos kunta tai kunnassa toimivat yksityiset palveluntuottajat ovat vieneet Vardaan tietoja eVakan käyttöönottoa edeltävältä ajalta, eVakaan pitää asettaa päivämäärä jota aiempaan Varda-dataan ei saa koskea. Tämä asetus luetaan `VardaEnv` -luokan kautta ympäristömuuttujasta `evaka.integration.varda.start_date`.

Jos eVakan käyttöä ollaan lopettamassa ja ollaan siirrytään toiseen varhaiskasvatusjärjestelmään voidaan asettaa `evaka.integration.varda.end_date` joka kertoo eVakalla ettei sen jälkeisiä tietoja viedä enää eVakasta Vardaan.

Mahdollisille jo Vardaan viedyille yksiköille pitää asettaa eVakan yksikkötietoihin Vardasta löytyvä toimipaikan OID ja palveluntarjoajan OID (joko kunta itse tai yksityinen palveluntarjoaja).

## Ajastus

Kun esitiedot on asetettu, varsinainen päivittäinen Vardan tietojen päivitys tapahtuu ajastetulla `ScheduledJob.vardaUpdate` -operaatiolla. 

## Peruslogiikka

Jokaisella Vardapäivityksellä
- Haetaan kaikki eVakan lapset jotka eivät löydy vielä `varda_state` -taulusta joilla on vakasijoitus ja lisätään ne sinne
- Käydään läpi kaikki `varda_state`-taulusta löytyvät lapset. Jokaiselle lapselle haetaan Vardaan vietävä data ja jos `varda_state`-taulusta löytyy jo olemassa oleva tila verrataan tähän. Jos tila on muuttunut tai sitä ei löydy viedään muutokset Vardaan. Onnistuneen operaation lopuksi tila talletetaan `varda_state` -tauluun

## Varda-virheet

Vardan tietojenviennissä syntyneet virheet näkyvät Varda lapsivirhe- ja yksikkövirhe -raporteissa. Tarkemmat kuvaukset Raportit- otsikon alla.

## Lapsen tietojen vieminen uudelleen Vardaan

Jos lapsen tiedot halutaan jostain syystä viedä Vardaan koko historian ajalta uudestaan, se onnistuu poistamalla kyseisen lapsen rivi `varda_state` -taulusta
