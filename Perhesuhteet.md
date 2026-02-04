# Perhesuhteet

Laki varhaiskasvatuksen asiakasmaksuista 2 § määrittelee, että perheellä tarkoitetaan "yhteistaloudessa avioliitossa tai avioliitonomaisissa olosuhteissa eläviä henkilöitä sekä molempien samassa taloudessa eläviä alaikäisiä lapsia".

Näiden henkilöiden tulot vaikuttavat varhaiskasvatusmaksuihin, ja näistä lapsista voi saada sisarusalennusta. Perhesuhteet vaikuttavat myös siihen, kuka näkee ja voi hallinnoida kenenkin lapsen tietoja eVakassa.

Jääkaappiterminologia tulee mallista, jossa perheeksi lasketaan samasta jääkaapista syövät henkilöt eli samassa taloudessa asuvat henkilöt.

# Suhdetyypit

eVakassa on neljä eri suhdetyyppiä, joilla on omat käyttötarkoituksensa.

## Huoltajuus

Lakisääteinen huoltajuussuhde aikuisen ja lapsen välillä. Tieto tulee DVV:stä (Digi- ja väestötietovirasto).

- Huoltajuussuhde on voimassa toistaiseksi, kunnes se erikseen poistetaan
- Lapsella voi olla useita huoltajia
- Vain DVV:n vahvistamat huoltajat voivat kirjautua eVakaan. Pelkkä tiedonsaantioikeus ei riitä.
- Huoltajuuden voi **estää** lapsikohtaisesti. Esto poistaa huoltajasuhteen ja lisää huoltaja-lapsi-parin estolistalle, jolloin DVV-päivitys ei luo suhdetta uudelleen. Kun esto puretaan, suhde palautuu ja huoltaja näkee koko historian.

Huoltajuutta ei voi luoda tai muokata manuaalisesti — se tulee aina DVV:stä. Ainoat käytettävissä olevat toimenpiteet ovat huoltajuuden estäminen ja eston purkaminen.

## Sijaishuoltaja

Aikarajattu hoitosuhde, joka luodaan aina manuaalisesti.

- Suhteella on **alkupäivä ja päättymispäivä**
- Samalla aikuinen-lapsi-parilla ei voi olla päällekkäisiä sijaishuoltajuussuhteita
- Sijaishuoltajalla on samat eVaka-oikeudet kuin DVV-huoltajalla voimassaoloaikana
- Lapsi, jolla on voimassa oleva sijaishuoltajuus, **jätetään pois automaattisesta perhemuodostuksesta** (VTJ-päivitys ei luo hänelle päämiehisyyttä)

## Päämiehisyys (jääkaappilapsi)

Yhdistää lapsen **päämieheen** eli aikuiseen, joka on taloudellisesti vastuussa lapsesta. Tämä suhde määrittää perheen kokoonpanon maksujen laskentaa varten.

- Suhteella on **alkupäivä ja päättymispäivä** (päättymispäivä on pakollinen, tyypillisesti päivä ennen lapsen 18-vuotissyntymäpäivää)
- Alkupäivä ei voi olla ennen lapsen syntymäpäivää
- Päättymispäivä ei voi olla lapsen 18-vuotissyntymäpäivänä tai sen jälkeen
- Lapsella ei voi olla päällekkäisiä päämiehisyyksiä (paitsi konfliktitilassa)
- Lapsi ei voi olla oma päämiehensä

## Jääkaappipuolisous

Yhdistää kaksi aikuista samaan talouteen.

- Suhteella on **alkupäivä** ja valinnainen **päättymispäivä** (tyhjä = voimassa toistaiseksi)
- Henkilöllä voi olla vain yksi puoliso kerrallaan (paitsi konfliktitilassa)
- Puolison tulot lasketaan mukaan maksuihin ja puolison lapset yhdistetään perheeseen sisarusalennusta varten

# Päämies

Evakassa jääkaappiperheellä on historiallisista syistä yksi ensisijainen päämies, vaikkakin molemmat aikuiset ovat yhteisvastuussa maksuista. Päämiehen nimi näkyy laskuissa. Puoliso merkitään kanssavelalliseksi.

On mahdollista laittaa osalle perheen lapsista päämieheksi toinen aikuinen ja osalle puoliso. Tämä voi olla haluttua jossain uusioperhetapauksissa, mutta evakan käyttäytyminen kaikissa tapauksissa on tällöin hankala määritellä tarkasti, joten sitä suositellaan lähtökohtaisesti välttämään.

## Päämiehen määrityslogiikka

Kun perheessä on kaksi aikuista (jääkaappipuolisosuhteen kautta), järjestelmä määrittää päämiehen seuraavasti:

1. Jos vain toisella puolisolla on lapsia → hän on päämies
2. Jos toisella on enemmän jääkaappilapsia → hän on päämies
3. Jos lapsimäärä on sama → se puoliso, jolla on nuorin lapsi, on päämies
4. Muuten → järjestelmä valitsee päämiehen deterministisesti (käytännössä tämä tilanne on erittäin harvinainen, koska se edellyttää molemmilta saman verran lapsia joista nuorimmat syntyneet samana päivänä)

Logiikka lasketaan erikseen puolisosuhteen kullekin aikavälille, joten eri ajanjaksoilla päämies voi olla eri henkilö.

# Perhesuhteiden luominen

## Automaatio hakemuksen pohjalta

Kun hakemus siirretään sijoitettaviin, yritetään sen pohjalta luoda perhesuhteita.

**Päämiehen valinta:**
Lähtökohtaisesti päämieheksi otetaan hakemuksen tekijä. Jos kuitenkin hakemuksen tekijä ei ole ennestään minkään perheen päämies JA hakemukselle merkitty puoliso asuu samassa osoitteessa JA on ennestään jonkun perheen päämies, käytetään päämiehenä puolisoa.

**Luotavat suhteet:**
- Päämiehisyys hakemuksen lapselle valitun päämiehen kanssa
- Jääkaappipuolisosuhde hakemuksen tekijän ja hakemukselle merkityn puolison välille (riippumatta osoitteista)
- Päämiehisyys hakemuksella mainituille sisaruksille valitun päämiehen kanssa

Mikäli jokin näistä suhteista on ristiriidassa olemassa olevien tietojen kanssa, se luodaan **konfliktitilaan**.

## Automaatio VTJ-tiedon pohjalta

Kun henkilö- tai huoltajuustietoja päivitetään VTJ:stä, yritetään sen pohjalta luoda perhesuhteita.

**Päämiehen valinta:**
Lähtökohtaisesti päämies on huoltaja, jonka tietoja päivitetään. Jos kuitenkin hänellä on tällä hetkellä evakassa jääkaappipuoliso, joka asuu samassa osoitteessa ja joka on jo jonkin perheen päämies, käsitellään tätä puolisoa perheen päämiehenä.

**Lapset, joille luodaan päämiehisyys**, täyttävät kaikki seuraavat ehdot:
- Lapsella on henkilötunnus
- Lapsi on alle 18-vuotias
- Lapsi asuu samassa osoitteessa päämiehen kanssa
- Lapsella ei ole sijaishuoltajaa
- Lapsen päämiehenä ei ennestään ole kyseinen päämies

**Päämiehisyyden aikaväli:**
- Alkupäivä = lapsen syntymäpäivä, jos lapsi on alle 3 kuukautta vanha; muuten päivityshetki
- Päättymispäivä = päivä ennen lapsen 18-vuotissyntymäpäivää

Mikäli lapsella on jo samalla aikavälillä joku muu päämies, jää suhde konfliktitilaan.

Jääkaappipuolisosuhteita ei luoda VTJ-tietojen pohjalta — ne syntyvät vain hakemuksilta tai manuaalisesti.

## Manuaalinen ylläpito

Työntekijät voivat luoda ja muokata päämiehisyys-, jääkaappipuoliso- ja sijaishuoltajasuhteita käyttöliittymän kautta.

Huoltajuutta ei voi luoda tai muokata manuaalisesti. Ainoat huoltajuuteen liittyvät toimenpiteet ovat huoltajan eVaka-oikeuksien estäminen ja eston purkaminen (ks. Huoltajuus-osio yllä).

# Konfliktit

Jos automaattinen perhesuhteen luominen (hakemukselta tai VTJ:stä) aiheuttaisi päällekkäisyyden olemassa olevan suhteen kanssa, uusi suhde luodaan konfliktitilaan.

**Konfliktitilassa oleva suhde:**
- Ei vaikuta maksuihin eikä näy normaaleissa hauissa
- Näkyy **Perhekonfliktit**-raportilla

**Konfliktin selvittäminen:**
- Jos alkuperäinen tieto on oikein → poista konfliktissa oleva rivi
- Jos uusi tieto on oikein → muokkaa alkuperäisen tiedon aikaväliä niin, ettei päällekkäisyyttä enää ole, ja klikkaa konfliktirivistä "yritä uudelleen" -nappia

# Perheyhteystiedot

Kullekin lapselle järjestelmä muodostaa listan perheyhteystiedoista roolin mukaan:

- **Lähihuoltaja** — huoltaja, joka asuu samassa osoitteessa lapsen kanssa
- **Lähisijaishuoltaja** — sijaishuoltaja, joka asuu samassa osoitteessa
- **Lähiaikuinen** — muu samassa taloudessa asuva aikuinen (esim. päämiehen puoliso, joka ei ole huoltaja)
- **Lähisisarus** — sisarus samassa jääkaappiperheessä
- **Etähuoltaja** — huoltaja, joka asuu eri osoitteessa
- **Etäsijaishuoltaja** — sijaishuoltaja, joka asuu eri osoitteessa

Henkilökunta voi muuttaa yhteystietojen prioriteettijärjestystä lapsikohtaisesti.

# Raportit

- **Perhekonfliktit**: Näyttää kaikki henkilöt, joilla on selvittämättömiä konfliktitilanteita. Katso tarkemmin [[Raportit]]-sivulta.
- **Päämiehettömät lapset** (Puuttuvat päämiehet): Näyttää lapset, joilla on voimassa oleva sijoitus mutta ei päämiehisyyssuhdetta. Sijaishuoltajalapset eivät näy tällä raportilla. Yleisiä syitä: päämies on kuollut, sijoitus luotu ilman hakemusta, tietojen siirtoon liittyvä ongelma. Katso tarkemmin [[Raportit]]-sivulta.
