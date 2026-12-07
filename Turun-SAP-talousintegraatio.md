# Turun SAP-talousintegraatio

eVaka lähettää Turun SAP:iin kahta aineistoa: asiakaslaskuja ja palvelusetelimaksuja. Molemmat ovat SAP IDoc -XML-tiedostoja (UTF-8), jotka eVaka siirtää SFTP:llä omiin hakemistoihinsa. Liittymä on yksisuuntainen, eli eVaka ei vastaanota SAP:sta tietoja.

| | Asiakaslaskut | Palvelusetelimaksut |
|---|---|---|
| IDoc-tyyppi | `ORDERS05` (myyntitilaus) | `FIDCCP02` (kirjanpitotosite) |
| Käynnistys | Talouskäyttäjä siirtää laskut laskutukseen | Talouskäyttäjä lähettää maksut |
| Tiedostonimi | `LAVAK_1002yyMMdd-hhmmss.xml` | `OLVAK_1002_0000001_yyMMdd-hhmmss-N.xml` |
| Tiedostojako | Kaikki laskut samassa tiedostossa | Oma tiedosto jokaista maksua kohden |
| Lähettäjä (`SNDPRN`) | `VAK_1002` | `VAK_1002` |
| Toteutus | [SapInvoiceGenerator.kt](https://github.com/espoon-voltti/evaka/blob/master/service/src/main/kotlin/evaka/instance/turku/invoice/service/SapInvoiceGenerator.kt) | [IdocGenerator.kt](https://github.com/espoon-voltti/evaka/blob/master/service/src/main/kotlin/evaka/instance/turku/payment/service/IdocGenerator.kt) |

## Asiakaslaskut (ORDERS05)

Integraatio jättää lähettämättä seuraavat laskut:
- **Hetuttomat**: lasku merkitään tilaan "Siirretään manuaalisesti".
- **Nollasummaiset ja negatiiviset**: lasku merkitään siirretyksi, mutta sitä ei kirjoiteta tiedostoon.

### Otsake

| Tieto | Segmentti/kenttä | Arvo |
|---|---|---|
| Organisaatiotiedot | `E1EDK14` (`QUALF`/`ORGID`) | Kiinteät: 006=`2E`, 007=`22`, 008=`2100`, 012=`ZMT`, 016=`A010`, 019=`VAK` |
| Laskun päivämäärä | `E1EDK03` (016 ja 024) | Laskupäivä |
| Laskun tunniste | `E1EDK02/BELNR` | vuosi + `A010` + eVakan laskunumero |
| Maksaja | `E1EDKA1` (roolit AG, RE, RG, WE) | Päämiehen hetu, nimi (max 2 × 35 merkkiä), osoite |
| Kanssavelallinen | `E1EDKA1` (rooli Y1) | Hetu, nimi, osoite (jos on) |
| Lisätietoteksti | `E1EDKT1` (Z002) | Kiinteä yhteystietoteksti |

### Rivit (`E1EDP01`)

| Tieto | Segmentti/kenttä | Lähde | Pituus |
|---|---|---|---|
| Määrä | `MENGE` | Laskurivin määrä | |
| Toimipaikka | `WERKS` | Kiinteä `102S` | 4 |
| **Kustannuspaikka** | `E1EDP02/BSARK` (048) | Yksikön kustannuspaikka, täytetään etunollilla 10 merkin mittaiseksi | 35 |
| Hinta | `E1EDP05/KRATE` (ZPR0) | Yksikköhinta, negatiivisessa etumerkki lopussa | |
| **Nimike** | `E1EDP19/IDTNR` (002) | Laskurivin tuotteen SAP-materiaalinumero | 35 |
| Yksikön nimi | `E1EDPT1` (ZZ01) | Yksikön nimi | 70 |
| Lapsen nimi | `E1EDPT1` (ZZ02) | Lapsen nimi | 70 |
| Jakso | `E1EDPT1` (ZZ03) | `pp.kk.vvvv-pp.kk.vvvv` | 70 |

Tuotteiden ja nimikkeiden vastaavuus:

| eVakan tuote | Nimike |
|---|---|
| Varhaiskasvatus, Oikaisu, Lisämaksu, Kokoaikainen varhaiskasvatus | `7246` |
| Esiopetusta täydentävä varhaiskasvatus | `7251` |
| Tilapäinen varhaiskasvatus | `7250` |
| Alennus | `9952` |
| Sairaspoissaolovähennys 50 % / 100 % | `7248` / `7247` |
| Poissaolovähennys 50 % / 100 % | `7244` / `7243` |
| Maksuton päivä | `8575` |
| Sovittujen tuntien ylitys | `9955` |

Integraatio lähettää nimikkeet 18-merkkisinä, etunollilla täytettyinä (esim. `000000000000007246`).

## Palvelusetelimaksut (FIDCCP02)

Integraatio jättää lähettämättä maksun, jos yksiköltä puuttuu IBAN, Y-tunnus tai palveluntuottajan tunnus tai jos summa ei ole positiivinen.

### Otsake (`E1FIKPF`)

| Tieto | Kenttä | Arvo |
|---|---|---|
| Yritys | `BUKRS` | `1002` |
| Tositelaji | `BLART` | `KR` |
| Tositepäivä | `BLDAT` | Maksupäivä |
| Kirjauspäivä, tilikausi, kausi | `BUDAT`, `GJAHR`, `MONAT` | Eräpäivä − 1 kk |
| Viite | `XBLNR` | `VAK` + vvvvkk + maksunumero (7 merkkiä) |
| Otsaketeksti | `BKTXT` | `eVAKA` |

### Rivit (`E1FISEG`)

1. **Toimittajarivi** (kirjausavain 31, kredit): kokonaissumma, eräpäivä, maksuehto `T000`. Kentässä `E1FINBU/RESERVE` välitetään palveluntuottajan Y-tunnus ja IBAN muodossa `Y-tunnus;IBAN`.
2. **Kulurivi, varhaiskasvatus** (kirjausavain 40, debet): summa, josta esiopetusosuus on vähennetty.
3. **Kulurivi, esiopetus** (kirjausavain 40, debet): mukana vain, jos yksikössä on esiopetuslapsia.

Kulurivien kirjaustunnisteet ovat kiinteitä:

| Kenttä | Pituus | Varhaiskasvatus | Esiopetus |
|---|---|---|---|
| Kustannuslaskentapiiri `KOKRS` | 4 | `1000` | `1000` |
| Kustannuspaikka `KOSTL` | 10 | Päiväkoti fi `31440` / sv `31441`, perhepäivähoito `31442`, ryhmäperhepäivähoito `31444` | `31410` |
| Pääkirjatili `HKONT` | 10 | `431500` | `430800` |
| Sisäinen tilaus `AUFNR` | 12 | Tyhjä (nollia) | Tyhjä (nollia) |
| Tulosyksikkö `PRCTR` | 10 | Tyhjä | Tyhjä |
| ALV-koodi `MWSKZ` | | `P4` | `P4` |
| Rivin teksti `SGTXT` | 50 | `eVAKA kk/vvvv` + yksikön nimi (enintään 35 merkkiä) | sama |

## Kirjaustunnisteiden rajoitteet

- **Käyttäjä voi ylläpitää vain yhtä kirjaustunnistetta**: yksikön kustannuspaikkaa (yksikön tiedot → Kustannuspaikka). Se on vapaa tekstikenttä, ja sitä käytetään vain asiakaslaskuilla.
- Kaikki muut tunnisteet ovat kiinteitä integraatiokoodissa, ja niiden muuttaminen vaatii ohjelmistomuutoksen. Tällaisia ovat nimikkeet, organisaatiotiedot sekä palvelusetelimaksujen kustannuspaikat ja tilit.
- Tilausnumerolle tai sisäiselle/tilastolliselle tilaukselle ei ole kenttää eVakassa. Palvelusetelimaksuissa sisäinen tilaus lähetetään tyhjänä.
- Kenttien enimmäispituudet määräytyvät SAP IDoc -skeemoista (`ORDERS05.xsd`, `FIDCCP02.xsd`).
