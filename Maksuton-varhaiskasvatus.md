# Maksuton tai osittain maksuton varhaiskasvatus

> **Huom:** eVakan pääkehittäjäkunnissa varhaiskasvatus on pääosin maksullista. Kokonaan maksutonta varhaiskasvatusta ei ole testattu tuotantokäytössä. Kunnan on syytä varmistaa käytäntöjen soveltuvuus omaan toimintaympäristöönsä.

Varhaiskasvatuslain mukaan maksutiedot on ilmoitettava Vardaan myös maksuttomasta varhaiskasvatuksesta. eVaka muodostaa Vardaan lähetettävät maksutiedot kahdella tavalla:

- **Maksuton palveluntarve** (maksukerroin 0): maksutiedot lähetetään Vardaan automaattisesti palveluntarpeen perusteella, eikä maksupäätöksiä tarvitse tehdä.
- **Muut palveluntarpeet**: maksutiedot lähetetään Lähetetty-tilassa olevilta maksu- ja arvopäätöksiltä. Ilman lähetettyä päätöstä näille jaksoille ei siirry Vardaan maksutietoja, vaikka lapsen maksu olisi 0 € (esimerkiksi maksumuutoksen tai huojennuksen takia).

Kunnan tason yleinen maksuttomuus kannattaa siis toteuttaa maksuttomilla palveluntarpeilla eikä esimerkiksi asettamalla enimmäismaksuksi 0 €.

## Maksuton palveluntarve

Kun kunta on päättänyt tarjota maksutonta varhaiskasvatusta jollekin lapsijoukolle (esimerkiksi kaikille lapsille tai tietyn ikäisille), maksuttomuus toteutetaan palveluntarpeilla, joiden **maksukerroin on 0**.

- Lapselle ei muodosteta maksupäätöstä. Jos perheessä on myös maksullisia lapsia, maksuton lapsi ei näy heidän maksupäätöksellään.
- Palveluseteliyksiköissä lapselle muodostetaan arvopäätös normaalisti.
- Vardaan lähetetään maksutieto, jonka maksun peruste on **yleinen maksuttomuus**. Asiakasmaksuksi ja palvelusetelin arvoksi lähetetään 0 €.
- Tulotietomuistutuksia ei lähetetä pelkästään maksuttomien palveluntarpeiden perusteella.

### Maksutiedon muodostaminen ilman päätöstä

Jos maksuttoman palveluntarpeen jaksolle on lähetetty maksu- tai arvopäätös (esimerkiksi palveluseteliyksikön arvopäätös), Vardaan lähetettävä maksutieto muodostetaan päätökseltä. Muille jaksoille maksutieto muodostetaan suoraan palveluntarpeesta:

- Huoltajiksi lähetetään lapsen päämies ja tämän puoliso siltä osin kuin he ovat lapsen huoltajia, ja perheen kooksi lasketaan päämies, puoliso ja heidän alaikäiset lapsensa. Laskenta tehdään eVakan perhesuhteista samalla tavalla kuin arvopäätöksiä muodostettaessa.
- Jos päämies, puoliso tai perheen koko muuttuu kesken palveluntarpeen, maksutieto jakautuu muutospäivästä kahdeksi.
- Jos lapsella ei ole jaksolla päämiestä, jaksolle ei muodostu maksutietoa, koska Varda ei hyväksy maksutietoa ilman huoltajaa.
- Perhesuhteet ovat eVakassa aikasarjatietoa, joten menneiden jaksojen perheen koko ei muutu, kun perhe muuttuu myöhemmin. Takautuvat korjaukset perhesuhteisiin päivittyvät Vardaan seuraavassa Varda-päivityksessä. Päätöksiltä muodostetuissa maksutiedoissa perheen koko on sen sijaan päätöshetken tilanne.

Jos maksuttoman palveluntarpeen lapselle on palveluseteliyksikössä kirjattu maksua korottava maksumuutos niin, että omavastuu on yli 0 €, Vardaan ei lähetetä yleistä maksuttomuutta, vaan maksun peruste määräytyy kuten maksullisilla palveluntarpeilla (maksu tai 5-vuotiaiden sijoitustyypeillä osittainen maksuttomuus).

## 5-vuotiaiden osittain maksuton varhaiskasvatus

Kun 5-vuotiaiden varhaiskasvatuksesta osa on maksutonta ja osasta peritään maksu, käytetään 5-vuotiaiden sijoitustyyppejä ja palveluntarpeita, joiden maksukerroin on suurempi kuin 0. Vardaan maksun perusteeksi lähetetään **osittainen maksuttomuus**.

## Lapsikohtaiset maksuvapautukset

Kun yksittäisen lapsen tai perheen maksu jätetään perimättä (esimerkiksi huojennuksena), maksuasetukset määritetään normaalisti tulorajoilla ja lapsen maksu nollataan maksumuutoksella. Päätöstyypillä päätös voidaan lisäksi merkitä huojennuspäätökseksi. Tällöin kyse ei ole kunnan yleisestä maksuttomuudesta, ja Vardaan maksun perusteeksi lähetetään **maksu** 0 €:n asiakasmaksulla.

### Maksumuutosten käyttö

Maksuttomille lapsille kirjataan lapsen tietoihin **maksumuutos** (muutostyyppi Huojennus, 100 %) halutulle ajanjaksolle. Tämä nollaa kyseisen lapsen maksun, mutta muiden lasten ja perheiden maksut lasketaan normaalisti tulotietojen perusteella.

Maksumuutos voidaan kirjata lapsikohtaisesti lapsen sivun Alennukset, vapautukset ja korotukset -osiossa.

### Päätöstyypin käyttö

Päätöstyyppi ei itsessään muuta maksua. Maksumuutoksen lisäksi maksupäätöksen tyypiksi voidaan asettaa luonnosvaiheessa:

- **Huojennus hyväksytty** — kokonainen vapautus maksuista
- **Osittainen huojennus hyväksytty** — osittainen vapautus (ei käytössä kaikissa kunnissa)

Huojennustyyppiset päätökset lähetetään aina manuaalisesti.

### Tulotiedot ja muistutukset

Tulotietomuistutukset lähetetään normaalisti perheille joilta peritään maksua. Vapautetuille perheille voidaan kirjata tulotiedot, joiden maksun peruste on "Huoltaja on suostunut korkeimpaan maksuluokkaan", ilman päättymispäivää muistutusten estämiseksi.

## Yhteenveto

| Tilanne | Toteutus | Maksun peruste Vardassa | Tulotietomuistutukset |
|---------|----------|-------------------------|-----------------------|
| Kunnan päätöksellä maksuton lapsijoukko | Palveluntarve, jonka maksukerroin on 0 | Yleinen maksuttomuus | Eivät lähde maksuttomien palveluntarpeiden perusteella |
| 5-vuotiaiden osittain maksuton varhaiskasvatus | 5-vuotiaiden sijoitustyyppi, maksukerroin yli 0 | Osittainen maksuttomuus | Lähtevät normaalisti |
| Lapsikohtainen vapautus | Maksumuutos (huojennus), tarvittaessa huojennuspäätöksenä | Maksu | Vapautetuille voi kirjata "Huoltaja on suostunut korkeimpaan maksuluokkaan" |
