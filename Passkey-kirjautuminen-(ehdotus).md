> **Status: ehdotus.** Tätä mekanismia ei ole otettu eVakaan tuotantokäyttöön. Sivu kuvaa ehdotettua kirjautumistapaa ja sen taustalla olevaa PoC-toteutusta. Tuotantotason toteutus tehdään PoC:n opin perusteella uudelleen.

| <img width="277" height="600" alt="eVaka asennettuna kotivalikkoon iPhonella, passkey kirjautuminen 1. vaihtoehtona" title="eVaka asennettuna kotivalikkoon iPhonella, passkey kirjautuminen 1. vaihtoehtona" src="https://github.com/user-attachments/assets/d298c6ac-f077-4e0f-a911-af823ffdfe7a" /> | <img width="277" height="600" alt="Passkey kirjautuminen käynnissä iPhonella" title="Passkey kirjautuminen käynnissä iPhonella" src="https://github.com/user-attachments/assets/67edde89-4187-424d-b7d7-3c112e022c71" /> | <img width="277" height="600" alt="Passkey avainten listaus omissa tiedoissa" title="Passkey avainten listaus omissa tiedoissa" src="https://github.com/user-attachments/assets/87598995-a5d8-47dd-877f-bfda11886188" /> |
| ------------- | ------------- | ------------- |
| eVaka asennettuna kotivalikkoon iPhonella, passkey kirjautuminen 1. vaihtoehtona | Passkey kirjautuminen käynnissä iPhonella | Passkey avainten listaus omissa tiedoissa |

eVakaan ehdotetaan **passkey-kirjautumista** uudeksi kevytkirjautumisen tavaksi sähköposti+salasana-kirjautumisen rinnalle. Passkey on standardiin perustuva (W3C WebAuthn / FIDO2) salasanaton kirjautumistapa, jossa käyttäjän laite (puhelin, tabletti tai tietokone) toimii kirjautumisavaimena ja käyttäjän biometrinen tunnistus tai laitteen PIN avaa avaimen käyttöön.

## Tavoite

- Tehdä eVakaan kirjautumisesta sujuvampaa ja turvallisempaa erityisesti mobiilikäytössä &mdash; vastaava kokemus kuin muissa moderneissa mobiilisovelluksissa.
- Tarjota phishing-proof, salasanavuodoille immuuni vaihtoehto kevytkirjautumiseen.

## Mekanismi käyttäjän näkökulmasta

1. **Käyttöönotto:** huoltaja kirjautuu ensin Suomi.fi:llä (vahva tunnistautuminen) ja lisää passkeyn omista tiedoistaan tai erillisestä ehdotusilmoituksesta. Suomi.fi-edellytys varmistaa, että passkey kytkeytyy oikeaan henkilöön.
2. **Arjen kirjautuminen:** huoltaja painaa kirjautumissivulla "Kirjaudu passkey-avaimella" ja vahvistaa kirjautumisen laitteensa biometriikalla tai PIN:llä. Käyttäjätunnusta tai salasanaa ei syötetä.
3. **Hallinta:** omissa tiedoissa on oma osio passkey-avaimille. Käyttäjä voi tarkastella käyttöhistoriaa ja poistaa avaimia laitekohtaisesti.

Onnistuneen passkey-kirjautumisen jälkeen istunto on käyttöoikeustasoltaan **`CITIZEN_WEAK`** &mdash; täsmälleen sama kuin sähköposti+salasana-kirjautumisen jälkeen. Vahvaa tunnistautumista vaativat toiminnot edellyttävät edelleen Suomi.fi:tä.

## Suhde olemassa oleviin kirjautumismekanismeihin

| Tunnistustapa | Käyttötaso | Rooli ehdotuksen jälkeen |
|---|---|---|
| Suomi.fi (vahva) | `CITIZEN_STRONG` | Ennallaan, edellytys passkeyn käyttöönotolle |
| Passkey (uusi) | `CITIZEN_WEAK` | Kevytkirjautumisen ensisijainen vaihtoehto |
| Sähköposti+salasana | `CITIZEN_WEAK` | Säilyy varavaihtoehtona kaikille käyttäjille |

Passkey **ei korvaa** mitään olemassa olevaa tapaa: kaikki nykyiset kirjautumismekanismit toimivat ennallaan, ja käyttäjä voi vapaasti valita itselleen sopivimman.

## Tietoturva pähkinänkuoressa

- **Yksityinen avain ei poistu laitteesta** &mdash; se syntyy ja säilyy laitteen turvasirussa (Secure Enclave, Android TEE/StrongBox tai TPM). Käyttöjärjestelmä antaa sovelluksille vain "allekirjoita tällä avaimella" -palvelun.
- **eVakassa tallennetaan julkinen puolisko**. Tietomurto eVakaan ei tuota hyökkääjälle käyttökelpoista dataa kirjautumiseen.
- **Kalasteluvarmuus** &mdash; passkey toimii vain oikealla domain-osoitteella. Väärennetylle sivustolle se kieltäytyy kirjautumasta.
- **Pilvisynkronointi (Apple iCloud Keychain, Google Password Manager, Microsoft) on päästä-päähän-salattu** &mdash; pilvitarjoaja ei näe avainten sisältöä, ja avain leviää käyttäjän muille saman tilin laitteille turvallisesti.

## PoC ja tunnetut kompastuskivet

PoC:n löytää branchistä `pwa-passkeys-push-poc`. Se osoittaa että käyttäjäkulku ja integrointi eVakan istuntomalliin toimivat, **mutta se ei ole tuotantokoodia** &mdash; mm. tallennus tehdään S3-paikkaratkaisuna eikä tietokantaa, eikä lokitusta tai kunnollista auditointia ole.

Pilotissa havaittuja käytön kompastuskiviä, joiden ratkaisu on pääosin käyttäjäohjeiden tehtävä:

- **Android-puhelin ilman Google-tiliä** ei näytä paikallista tallennusvaihtoehtoa &mdash; vain ulkoisten avainten ja toisen laitteen vaihtoehdot. (Havaittu pilotissa.)
- **Sosiaalisen median sisäinen selain** ei aina tue WebAuthnia.
- **Perheen yhteinen tietokone tai lainattukone** &mdash; sama OS-profiili tarkoittaa jaettua pääsyä avaimiin.

Sähköposti+salasana toimii kaikissa näissä tilanteissa varavaihtoehtona.


Liittyvät wiki-sivut: [[Kevytkirjautuminen]], [[Huoltajan-kirjautuminen]], [[Sessiohallinta-ja-kirjautumismekanismit]]
