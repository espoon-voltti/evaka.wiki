> **Status: toteutettu.** Passkey-kirjautuminen on yhdistetty eVakan masteriin ([PR #9567](https://github.com/espoon-voltti/evaka/pull/9567), 26.8.2026). Tämä sivu kuvaa toteutuneen mekanismin; sivun nimessä oleva "(ehdotus)" on historiallinen jäänne. Käyttöliittymässä ominaisuudesta käytetään termiä **pääsyavain (passkey)**.

<img height="600" alt="eVaka asennettuna kotivalikkoon iPhonella, passkey kirjautuminen 1. vaihtoehtona" title="eVaka asennettuna kotivalikkoon iPhonella, passkey kirjautuminen 1. vaihtoehtona" src="https://github.com/user-attachments/assets/d298c6ac-f077-4e0f-a911-af823ffdfe7a" />

<img height="600" alt="Passkey kirjautuminen käynnissä iPhonella" title="Passkey kirjautuminen käynnissä iPhonella" src="https://github.com/user-attachments/assets/67edde89-4187-424d-b7d7-3c112e022c71" />

<img height="600" alt="Passkey avainten listaus omissa tiedoissa" title="Passkey avainten listaus omissa tiedoissa" src="https://github.com/user-attachments/assets/87598995-a5d8-47dd-877f-bfda11886188" />

eVakassa on **passkey-kirjautuminen** kevytkirjautumisen tapana sähköposti+salasana-kirjautumisen rinnalla. Passkey on standardiin perustuva (W3C WebAuthn / FIDO2) salasanaton kirjautumistapa, jossa käyttäjän laite (puhelin, tabletti tai tietokone) toimii kirjautumisavaimena ja käyttäjän biometrinen tunnistus tai laitteen PIN avaa avaimen käyttöön.

## Tavoite

- Tehdä eVakaan kirjautumisesta sujuvampaa ja turvallisempaa erityisesti mobiilikäytössä &mdash; vastaava kokemus kuin muissa moderneissa mobiilisovelluksissa.
- Tarjota phishing-proof, salasanavuodoille immuuni vaihtoehto kevytkirjautumiseen.

## Mekanismi käyttäjän näkökulmasta

1. **Käyttöönotto:** huoltaja kirjautuu ensin Suomi.fi:llä (vahva tunnistautuminen) ja luo pääsyavaimen omien tietojen "Pääsyavainkirjautuminen"-osiossa, joka näkyy sähköpostikirjautumisosion yläpuolella. Suomi.fi-edellytys varmistaa, että passkey kytkeytyy oikeaan henkilöön. Avain saa nimen, joka esitäytetään avaimen tallentaneen palvelun nimellä (esim. "Google Password Manager", tunnistus AAGUID:n perusteella) ja jonka voi vaihtaa. Avaimia voi olla enintään 10 per käyttäjä, ja lisäyksestä lähtee ilmoitussähköposti.
2. **Arjen kirjautuminen:** kirjautumissivulla on "Kirjaudu pääsyavaimella (passkey)" -vaihtoehto, kun selain tukee WebAuthnia. Käyttäjä vahvistaa kirjautumisen laitteensa biometriikalla tai PIN:llä; käyttäjätunnusta tai salasanaa ei syötetä. Viimeksi käytetty kirjautumistapa muistetaan (localStorage) ja nostetaan listan kärkeen "käytetty viimeksi" -merkinnällä. Lisäksi sähköpostikirjautumislomakkeen käyttäjätunnuskentän autofill tarjoaa pääsyavaimia (WebAuthn conditional mediation).
3. **Hallinta:** omien tietojen pääsyavainosiossa näkyy jokaisesta avaimesta nimi, laitetyyppi, käyttöjärjestelmä ja selain, luontiaika sekä viimeisin käyttöaika. Avaimen voi nimetä uudelleen tai poistaa. Listan katselu onnistuu myös kevytkirjautuneena, mutta avaimen lisääminen, nimeäminen ja poistaminen vaativat Suomi.fi-kirjautumisen. Poistosta lähtee ilmoitussähköposti, ja poisto kirjaa ulos käyttäjän muut kevytistunnot.

Onnistuneen passkey-kirjautumisen jälkeen istunto on käyttöoikeustasoltaan **`CITIZEN_WEAK`** &mdash; täsmälleen sama kuin sähköposti+salasana-kirjautumisen jälkeen. Vahvaa tunnistautumista vaativat toiminnot edellyttävät edelleen Suomi.fi:tä. Passkey-kirjautuminen osallistuu myös samaan uuden laitteen tunnistukseen (ilmoitussähköposti uudesta selaimesta) kuin sähköpostikirjautuminen.

## Suhde muihin kirjautumismekanismeihin

| Tunnistustapa | Käyttötaso | Rooli |
|---|---|---|
| Suomi.fi (vahva) | `CITIZEN_STRONG` | Ennallaan, edellytys passkeyn käyttöönotolle ja hallinnalle |
| Passkey | `CITIZEN_WEAK` | Kevytkirjautumisen ensisijainen vaihtoehto |
| Sähköposti+salasana | `CITIZEN_WEAK` | Säilyy varavaihtoehtona kaikille käyttäjille |

Passkey **ei korvaa** mitään olemassa olevaa tapaa: kaikki aiemmat kirjautumismekanismit toimivat ennallaan, ja käyttäjä voi vapaasti valita itselleen sopivimman.

## Tietoturva pähkinänkuoressa

- **Yksityinen avain ei poistu laitteesta** &mdash; se syntyy ja säilyy laitteen turvasirussa (Secure Enclave, Android TEE/StrongBox tai TPM). Käyttöjärjestelmä antaa sovelluksille vain "allekirjoita tällä avaimella" -palvelun.
- **eVakassa tallennetaan julkinen puolisko**. Tietomurto eVakaan ei tuota hyökkääjälle käyttökelpoista dataa kirjautumiseen.
- **Kalasteluvarmuus** &mdash; passkey toimii vain oikealla domain-osoitteella. Väärennetylle sivustolle se kieltäytyy kirjautumasta.
- **Pilvisynkronointi (Apple iCloud Keychain, Google Password Manager, Microsoft) on päästä-päähän-salattu** &mdash; pilvitarjoaja ei näe avainten sisältöä, ja avain leviää käyttäjän muille saman tilin laitteille turvallisesti.

## Toteutus

Toteutus kattaa kaikki kolme kerrosta:

- **Service:** WebAuthn-seremoniat hoitaa Yubicon java-webauthn-server-kirjasto (`PasskeyService`). Rekisteröinnissä vaaditaan resident key ja käyttäjän varmennus (user verification). Avaimet tallennetaan Postgresiin `citizen_passkey`-tauluun (credential id, julkinen avain, allekirjoituslaskuri, AAGUID, transports, nimi, laite- ja selaintiedot User-Agentista, viimeisin käyttöaika). Rekisteröintihaaste säilyy `citizen_passkey_registration`-taulussa 5 minuuttia ja on kertakäyttöinen. Avainten enimmäismäärä on 10 per kansalainen (`MAX_PASSKEYS_PER_CITIZEN`).
- **Apigw:** kirjautumisen haaste säilytetään Redisissä 5 minuuttia ja kulutetaan kertakäyttöisesti (`GETDEL`). Onnistunut kirjautuminen luo `CITIZEN_WEAK`-istunnon (authType `citizen-passkey`). Avaimen poisto apigw:n kautta mitätöi käyttäjän muut kevytistunnot.
- **Frontend:** kirjautumissivu uudistettiin samassa yhteydessä; passkey-vaihtoehto näytetään kun selain tukee WebAuthnia (erillistä feature flagia ei ole). Sähköpostikirjautumislomake tukee passkey-autofilliä (conditional mediation). Omissa tiedoissa on hallintaosio inline-nimeämisellä ja poistovahvistuksella.

Kaikki tapahtumat auditoidaan (mm. `CitizenPasskeyLogin`, `CitizenPasskeyRegister`, `CitizenPasskeyDelete` security-tason tapahtumina), ja avaimen lisäyksestä ja poistosta lähetetään käyttäjälle ilmoitussähköposti.

### Käyttöönotto ympäristössä

WebAuthn vaatii ympäristökohtaisen konfiguraation: `evaka.webauthn.rp_id` (relying party ID, käytännössä domain) ja `evaka.webauthn.origin`. Ilman konfiguraatiota backend hylkää passkey-toiminnot. Paikallisessa kehityksessä arvot ovat `localhost` ja `http://localhost:9099`.

## Historia ja tunnetut kompastuskivet

Toteutusta edelsi PoC branchissä `pwa-passkeys-push-poc`, jolla käyttäjäkulku ja integrointi eVakan istuntomalliin todennettiin. Tuotantototeutus tehtiin PoC:n opin perusteella uudelleen PR:ssä #9567: mm. S3-paikkaratkaisun tilalle tuli tietokantatallennus, ja mukaan tulivat auditointi, ilmoitussähköpostit ja istuntojen mitätöinti.

Pilotissa havaittuja käytön kompastuskiviä, joiden ratkaisu on pääosin käyttäjäohjeiden tehtävä:

- **Android-puhelin ilman Google-tiliä** ei näytä paikallista tallennusvaihtoehtoa &mdash; vain ulkoisten avainten ja toisen laitteen vaihtoehdot. (Havaittu pilotissa.)
- **Sosiaalisen median sisäinen selain** ei aina tue WebAuthnia.
- **Perheen yhteinen tietokone tai lainattu kone** &mdash; sama OS-profiili tarkoittaa jaettua pääsyä avaimiin.
- **Kaikki salasanamanagerit eivät tuota täysin standardinmukaisia vastauksia** &mdash; esim. 1Passwordin puuttuva `clientExtensionResults` paikataan frontendissä.

Sähköposti+salasana toimii kaikissa näissä tilanteissa varavaihtoehtona.

## Jatkokehitys

Nykyinen toteutus ei vielä aktiivisesti markkinoi passkey-kirjautumista käyttäjille: pääsyavaimen luonti löytyy omista tiedoista, mutta erillisiä ehdotusilmoituksia tai kehotteita ei näytetä. Aktiivinen käyttöönoton edistäminen lisätään myöhemmissä vaiheissa, kun huoltajien PWA-sovellus otetaan käyttöön.


Liittyvät wiki-sivut: [[Kevytkirjautuminen]], [[Huoltajan-kirjautuminen]], [[Sessiohallinta-ja-kirjautumismekanismit]]
