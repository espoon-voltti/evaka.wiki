# Lomakepohjaeditori

Pääkäyttäjä voi luoda erilaisia täytettäviä lomakkeita, joihin hän määrittelee kysymykset ja muun sisällön. Lapsen sivulla Lapsen asiakirjat osiossa lapselle voidaan avata näitä esimääriteltyjä lomakkeita.

Lomakepohjaa luotaessa asetetaan:
* Lomakepohjan nimi (näkyy lomakkeella otsikkona lapsen nimen ja syntymäajan lisäksi)
* Voimassaoloaika (tällä välillä uuden lomakkeen avaaminen lapselle on sallittu)
* Lomakkeen tyyppi (esim Pedagoginen arvio, HOJKS tai Muu päätös - kuvattu tarkemmin alempana)
* Käytössä sijoituksilla (avattavissa vain lapselle jonka sijoitusmuoto on joku valituista)
* Lomakkeen kieli (sisällön kieli ja rajaus lapsen sijoitusyksikön kielen mukaan?)
* Tehtäväluokka (TOS-numero, täytyy syöttää jos lomakkeesta tulee kerätä asianhallinnan metatiedot)
* Salassapidettävyys, ym. lakiteknisiä yksityiskohtia

Seuraavaksi lomakepohjalle lisätään osioita ja niiden alle erilaisia kysymyksiä ja tekstikappaleita. Erikseen avattavat infotekstit näkyvät vain henkilökunnalle, ei huoltajille. Lomakepohja tallennetaan luonnoksena tallenna napista. Kun lomake on valmis käyttöön, raksi "Valmis julkaistavaksi" ja paina tallenna. Julkaistua pohjaa ei voi enää muokata kuin voimassaoloajan osalta.

# Julkaisu huoltajalle

Useimmat lomakkeet (pois lukien Kuntalaisen lomake ja Muu päätös) voidaan julkaista lapsen huoltajille nähtäväksi koska vain. Tällöin sen hetkinen versio ilmestyy kuntalaiselle nähtäväksi ja kuntalainen saa sähköpostiin tiedon julkaisusta. Sen jälkeiset muutokset eivät päivity huoltajalle ennen uutta julkaisua. Lomake julkaistaan automaattisesti myös aina seuraavaan tilaan siirryttäessä.

# Lomaketyypit

Lomakepohjan tyypillä on vaikutusta mahdollisiin lomakkeen tiloihin, ryhmittelyyn käyttöliittymässä ja mahdollisesti tilastointiin. Osaan liittyy myös erikoistoiminnallisuutta.

## Varhaiskasvatussuunnitelma, Esiopetuksen oppimissuunnitelma, HOJKS

Tilat: Luonnos, Laadittu, Valmis

Tämän tyyppiset lomakkeet siirretään automaattisesti Valmis-tilaan ja julkaistaan niiden lomakepohjan voimassaolon päätyttyä. Pohjan voimassaolo on näissä tarkoitus asettaa aina lukukaudeksi.

## Pedagoginen selvitys, Pedagoginen arvio, Muu lomake

Tilat: Luonnos, Valmis

## Kuntalaisen lomake - perus

Tilat: Luonnos, Täytettävänä huoltajalla, Valmis

Kuntalaisen lomake avataan henkilöstön toimesta, jonka huoltaja voi täyttää vahvasti tunnistautuen ja lähettää takaisin henkilöstölle. Kyseisiä lomakkeita voivat olla esimerkiksi: medialupalomake ja varhaiskasvatuksen aloituskeskustelulomake.

_TODO_

## Muu päätös (toteutus kesken!)

Tilat: Luonnos, Päätösesitys, Valmis (hyväksytty/hylätty/mitätöity)

Tällainen lomake on virallinen päätös, jolla toteutetaan esimerkiksi tuen päätökset.

### Luonnos

Luonnos-tilassa tyypillisesti esimerkiksi VEO tai yksikön johtaja valmistelee päätöksen täyttämällä lomakkeen. Lomaketta voi vuorotellen muokata useampi henkilö ja kirjata esim omat lausuntonsa. Kun lomake on valmis päätöksen tekoa varten, valitaan päätöksen tekijä ja painetaan Lähetä päättäjälle.

### Päätösesitys

Päätöksen tekijäksi valittu virkailija näkee navigaatiopalkissa Raportit kohdassa notifikaatiopallon odottavasta päätöksestä. Toimia odottavat päätökset näkee Muut päätökset -raportilta. Päätöksen tekijäksi valittu voi hyväksyä tai hylätä päätöksen. Päätöstä hyväksyttäessä sille asetetaan voimassaoloaika, joka voi olla toistaiseksi voimassaoleva. Päätöksen voi myös palauttaa luonnokseksi korjausta varten. 

### Valmis (hyväksytty/hylätty/mitätöity)

Kun päätös on hyväksytty tai hylätty, julkaistaan se huoltajalle nähtäväksi sekä lähetetään muodostettu pdf-tiedosto suomi.fi viestillä. Tämän tyyppistä lomaketta ei voi julkaista muissa vaiheissa.

Mikäli päätös on hyväksytty, voi päätöksen tekijä tai pääkäyttäjä myöhemmin merkitä sen mitätöidyksi.

# Yhtäaikainen muokkaus

Lomakkeita ei voi muokata yhtä aikaa. Kun käyttäjä avaa lomakkeen muokkaustilassa sen muokkaus lukitaan muilta käyttäjiltä. Lukitus vapautuu kun lomakkeen muokkaamisen lopettaa joksikin aikaa (15min?).