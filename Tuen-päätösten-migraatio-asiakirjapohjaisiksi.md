Vanhan malliset (2022 - 2025) tuen päätöksen tulee migratoida asiakirjapohja-järjestelmään ennen kuin tuki vanhan mallisille tuen päätöksille poistetaan eVakasta.

Muutos [#7355](https://github.com/espoon-voltti/evaka/pull/7355) lisäsi eVakaan työkalut tehdä tämä migraation, mutta se on ajettava ja tarkistettava manuaalisesti.

## Askeleet

| a | Kuvaus | Työkalu | Osapuoli |
| -- | -- | -- | -- |
| 1. | Korvaavien asiakirjapohjien tuonti eVakaan | [Template JSON tiedostot](https://github.com/espoon-voltti/evaka/tree/master/service/src/main/resources/document-templates) | Pääkäyttäjä |
| 2. | Migraation ajo | [migrate_{daycare\|preschool}_decisions.sql](https://github.com/espoon-voltti/evaka/tree/master/service/src/main/resources/db/scripts)  | Ylläpitötiimi |
| 3. | Määrien tarkastus | [migrate_assistance_decision_counts.sql](https://github.com/espoon-voltti/evaka/blob/master/service/src/main/resources/db/scripts/migrate_assistance_decision_counts.sql) | Ylläpitötiimi |
| 4. | Katselmointi | Manuaalinen tarkastus esim. satunnaisotannalla | Pääkäyttäjä |

1. Template JSONi on luotu vastaamaan Espoon tuen päätöksiä, joten niihin täytyy mahdollisesti tehdä pieniä muutoksia muissa kunnissa. Kysymyksiä ei saa lisätä/poistaa, ainoastaan muokata niiden tekstejä.
2. Laittaa ajoon async jobit jotka tekevät itse migraation. Seurattava logeilta, ettei tapahdu mitään odottamattomia virheitä.
3. Tarkastetaan, että vanhanmuotoisia päätöksiä ja migratoituja päätöksiä löytyy yhtä paljon.
4. Tarkastetaan, että etenkin kuntakohtaiset erikoisuudet näkyvät OK ja PDF-lataus toimii.

Näiden askeleiden jälkeen migratoidut päätökset, eli asiakirjat joissa:
```
document_document.type = 'MIGRATED_DAYCARE_ASSISTANCE_NEED_DECISION' OR
document_document.type = 'MIGRATED_PRESCHOOL_ASSISTANCE_NEED_DECISION'
```
ovat näkyvissä vain pääkäyttäjälle.

Katselmoinnin jälkeen voidaan tehdä ns. yliheitto, eli tuoda migratoidut päätökset näkymään kaikille käyttäjäryhmille ja vastaavasti piilottaa vanhaa tietomallia käyttävät näkymät.

Nämä vanhat tietomallit ja tietokantataulut on tarkouitus poistaa sen jälkeen kun migratoidut päätökset on otettu käyttöön.