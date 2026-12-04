# Yleiskuvaus

Ehdottava esiopetus eVakassa koostuu kahdesta osiosta: 
- tulevat esikoululaiset raportti mahdollistaa eVakan tietojen viemisen ulkopuoliseen järjestelmään lasten jaottelemiseksi esiopetuspaikkoihin ja
- esiopetusaineiston lukeminen mahdollistaa esiopetushakemusten luomisen ulkoisesta lähteestä tulevan aineiston perusteella.

## Tulevat esikoululaiset raportti

eVakassa on olemassa Tulevat esikoululaiset raportti, joka koostuu kolmesta erillisestä CSV tiedoston muodostavasta latauksesta:

- tulevat esikoululaiset
- yksiköt, joissa esiopetusta järjestetään
- tulevien esikoululaisten nykyiset yksiköt

Tulevat esikoululaiset -osio listaa lapset, jotka iän perusteella aloittavat seuraavana syksynä esiopetuksessa. Tiedosto sisältää lapsen henkilö- ja osoitetietoja, lapsen eVaka ID:n sekä viittauksen lapsen nykyiseen sijoitusyksikköön. Lisäksi raportille on mahdollista lisätä muita lapsen sijoittamista helpottavia lisätietoja erilliseen `ominaisuudet` kenttään.

Esiopetusyksiköt -osio sisältää listauksen esiopetusta antavista yksiköistä. Tiedosto sisältää yksikön sijainti- ja kokotiedot sekä yksikön eVaka ID:n. Lisäksi raportille on mahdollista lisätä muita lasten sijoittamista helpottavia lisätietoja erilliseen `ominaisuudet` kenttään.

Nykyiset yksiköt tiedosto sisältää esiopetukseen siirtyvien lasten nykyiset yksiköt. Tiedoston sisältö vastaa esiopetusyksiköt tiedoston sisältöä ilman `ominaisuudet` kenttää.

Raportti on oletuksena käytettävissä pääkäyttäjän roolilla.

## Esiopetusaineiston lukeminen

Esiopetusaineisto voidaan lukea eVakaan ulkoisesta lähteestä tuotavana CSV-tiedostona, mikä sisältää Lapsi ID:n ja yksikkö ID:n. Tiedoston tulee muodostua otsikkorivistä sekä listasta lapsi - yksikkö pareja puolipisteellä erotettuna. Parin lapsitieto voi olla joko henkilötunnus tai eVaka ID, yksikön tulee olla aina eVaka ID. Työkalu ei ota kantaa millä tavalla tiedosto on muodostettu (koneellisesti, käsin, tms.) kunhan muoto oikea ja sisällöt valideja. Tiedoston muoto tulee olla seuraavanlainen:

```
lapsen_id;esiopetusyksikon_id
111111A9999;22222222-2222-2222-2222-222222222222
11111111-1111-1111-1111-111111111111;22222222-2222-2222-2222-222222222222
...
```

Tiedoston syöttämisen yhteydessä tarkistetaan perustiedot, kuten tulevan esiopetuskauden olemassaolo, sekä lasketaan luotavien hakemusten määrä ja se, kuinka monella lapsella on jo esiopetushakemus tulevalle kaudelle. Tuonti tekee uuden hakemuksen myös näille lapsille. Tallentamisen yhteydessä jokaisesta tiedoston parista muodostetaan paperihakemus ja viedään se konfiguraatiomuuttujassa määritettyyn tilaan. Mikäli lapsen tietona on henkilötunnus, tarkistetaan ensin lapsen olemassaolo eVakassa ja lapsen puuttuessa haetaan tiedot VTJ:stä.

Hakemukset ja päätösluonnokset luodaan järjestelmän (eVaka) nimissä. Päätöksen päättäjä määräytyy kuten muissakin paikkapäätöksissä, ks. [[Päätökset]].

Toiminto on oletuksena käytettävissä pääkäyttäjän roolilla.

### Toimintaan vaikuttavat konfiguraatiomuuttujat

- **Palveluntarve** (`evaka.placement_tool.service_need_option_id`): Hakemukseen asetettava palveluntarve voidaan määrittää ympäristömuuttujalla. Palveluntarpeen olemassaolo määrittää myös muodostettavien hakemusten tyypin; puuttuva palveluntarve muodostaa pelkästään esiopetushakemuksia, määritelty palveluntarve muodostaa esiopetus + liittyvä varhaiskasvatus hakemuksia.

- **Hakemusten tila tuonnin jälkeen** (`FeatureConfig.placementToolApplicationStatus`): Määrittää, mihin tilaan luodut hakemukset viedään. Asetus määritetään eVakan servicen ominaisuuslipulla ja vaihtelee kunnittain. Oletus on Saapunut (`SENT`). Tuetut arvot:
  - **Saapunut** (`SENT`): Hakemus näkyy huoltajalle. Huoltaja saa palveluohjauksen nimissä eVaka-viestin esitäytetystä hakemuksesta ja siitä tavallisen sähköposti-ilmoituksen. Palveluohjaus käsittelee hakemuksen tavalliseen tapaan.
  - **Odottaa sijoitusta** (`WAITING_PLACEMENT`): Hakemus ei näy huoltajalle, eikä huoltaja saa viestiä. Huoltaja näkee vasta päätökset. Palveluohjaus tekee sijoitussuunnitelman.
  - **Päätöksen valmistelu** (`WAITING_DECISION`): Kuten edellinen, mutta eVaka tekee lisäksi sijoitussuunnitelman tiedostossa annettuun yksikköön sekä päätösluonnokset. Esiopetuksen jakso on tuleva esiopetuskausi, ja liittyvän varhaiskasvatuksen jakso jatkuu heinäkuun loppuun. Palveluohjaus lähettää sijoitusehdotukset johtajille tai päätökset suoraan.

  Muita arvoja ei tueta.

## Kuntakohtaisia huomioita

### Turku

Turussa esiopetuspaikka määräytyy oppilaaksiottoprosessin mukaisesti. Käytännössä periaatteet ovat seuraavat:

1. Esiopetuspaikka osoitetaan lapsen kotiosoitteen mukaisen oppilasalueen esiopetusyksiköstä, joka sijaitsee Turun kaupungin ylläpitämässä peruskoulussa tai Turun kaupungin ylläpitämän peruskoulun yhteydessä tai pihapiirissä sijaitsevassa päiväkodissa, taikka oppilasalueen muusta erillisestä Turun kaupungin ylläpitämästä esiopetusyksiköstä.
2. Esiopetuspaikka osoitetaan kunnallisesta päiväkodista.
3. Esiopetuspaikka osoitetaan Turun kaupungin kulloinkin voimassa olevan päätöksen mukaisesta yksityisestä esiopetusyksiköstä.
Lähtökohtana on, ettei laste siirretä esiopetusta varten päiväkodista toiseen.

Turussa esiopetuspaikkojen järjestämiseen käytetään ulkoista optimointityökalua. eVakasta otetaan yllä olevat raportit, jotka ajetaan optimointityökaluun. Kun optimointi on tehty, tiedot siirretään eVakan pääkäyttäjän toimesta takaisin eVakaan, jossa tiedoista tulee eVakan esiopetushakemuksia. Hakemusten käsittelyprosessi menee kunnan toimintatavan mukaisesti. Turussa esiopetus- ja VALMO-päätökset menevät suoraan "paikka otettu vastaan"-tilaan, koska esiopetuspaikka osoitetaan. Tässä pitää huomioida erityisesti lapset, joiden huoltosuhdetta ei ole vahvistettu DVV:stä.

Huomioitavia asioita liittyen esiopetusaineiston lataamiseen eVakaan:


Koska esiopetuksen järjestäminen tehdään eVakassa etupainotteisesti, on esiopetuksen hakukaudella merkitystä mm. seuraaviin asioihin:
- esiopetushakemusten muokkaus
- sijoitusehdotusten hyväksyminen

### Tampere

Tampereella esiopetuspaikka määräytyy esioppilaan kotiosoitteen perusteella (koulupolkualueet). Esioppilaat aloittavat esiopetuksen tulevassa persuopetuksen yksikössä eli pääsääntöisesti lähikoulussa. Mikäli lapsi tarvitsee ilta/vuorohoitoa tai hakeutuu montessoriopetukseen, huoltaja ilmoittaa lapsen esiopetukseen normaaliin tapaan.  Mikäli lapsella on turvakielto tai lapsi muuttaa Tampereelle prosessin alkamisen (VTJ-haku) jälkeen, huoltajan tulee ilmoittaa lapsi esiopetukseen normaaliin tapaan. 

Ehdottava esiopetuspaikka määritellään lapsen kotiosoitteen mukaan koulupolkualueisiin Tampereen Paikkatiedon ohjelmassa. Mikäli koulupolkualueelle kuuluu useampi koulutalo, määritellään tarkempi oppilaaksiottoraja ko. ohjelmaan. Koulupolkualueet ja tarkat oppilaaksiottorajat tarkistetaan vuosittain syksyllä, ennen seuraavan vuoden prosessin alkamista. eVakan pääkäyttäjät ilmoittavat Paikkatiedon asiantuntijalle seuraavan vuoden EO-yksiköt (yksikön nimen tulee vastata eVakassa ja Paikkatiedon ohjelmassa). Paikkatiedon ohjelmassa on VTJ-haku, jonka perusteella kaikki Tampereella asuvat tulevat esiopetusikäiset lapset haetaan kotiosoitteen mukaan omalle koulupolkualueelle ja koulutaloon.

VTJ-hausta muodostuu CSV-tiedosto, jossa lapset on "sijoitettu" tulevaan koulupolun mukaiseen esiopetukseen. CSV-tiedosto ajetaan pääkäyttäjien toimesta eVakaan, jonka seurauksena esioppilaalle muodostuu hakemus koulupolun mukaiseen yksikköön. Hakemus ei tässä vaiheessa näy huoltajalle. Palveluohjaus lähettää sijoitusehdotukset varhaiskasvatusyksikön johtajille tarkistettavaksi. Johtaja tarkistaa ehdotukset Ehdottava EO - raportilta, Raportit välilehdeltä. Sijoituehdotukset näkyvät myös käyttöliittymässä Hakuprosessi-välilehdellä. Johtaja voi tässä kohtaa ainoastaan hylätä sijoitusehdotuksen, jos tietää, että oppilas on esim. muuttamassa tai jostain muusta syystä ei ole tulossa koulupolun mukaiseen yksikköön. Kun johtajat ovat tarkistaneet omaan yksikköön tulevat lapset, palveluohjaus lähettää kaikille huoltajille samanaikaisesti ehdottavan EO-päätöksen eli hyväksyy sijoitusehdotukset johtajien puolesta. Tällä varmistetaan, että päätösehdotukset lähtevät huoltajille koordinoidusti ja samanaikaisesti. 

Huoltajalle menee ilmoitus eVakasta, että eVakaan on tullut uusi päätös. Sijoitusehdotuksen hyväksyminen lähettää myös suomi.fi -viestin ja virallisen päätöksen. Huoltaja hyväksyy ehdotavan EO-päätöksen omassa käyttöliittymässään. Ensin hyväksytään EO-paikka ja sen jälkeen esiopetuksen täydentävän toiminnan paikka. Kaikille esioppilaille lähetään täydentävästä toiminnasta ehdotus, joka on täydentävä toiminta max 5 h. Tämä on Tampereella yleisimmin käytössä oleva palveluntarve. Huoltaja voi myöhemmin vaihtaa palveluntarvetta tai hylätä täydentävän toiminnan päätösehdotuksen kokonaan, mikäli lapsi ei osallistu täydentävään toimintaan.

Mikäli huoltaja hylkää päätösehdotukset, tulee hänen ilmoittaa lapsi esiopetukseen normaaliin tapaan (esim. vuorohoito, montessori tms.). 

