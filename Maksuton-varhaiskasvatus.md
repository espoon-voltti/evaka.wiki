# Maksuton tai osittain maksuton varhaiskasvatus

> **Huom:** eVakan pääkehittäjäkunnissa varhaiskasvatus on maksullista, eikä maksutonta varhaiskasvatusta ole testattu tuotantokäytössä. Alla kuvatut menettelytavat perustuvat eVakan olemassa oleviin toiminnallisuuksiin, joiden avulla maksuton varhaiskasvatus on mahdollista toteuttaa ilman koodimuutoksia. Kunnan on syytä varmistaa käytäntöjen soveltuvuus omaan toimintaympäristöönsä.

Myös kunnissa joissa varhaiskasvatus on kokonaan tai osittain maksuton, maksupäätökset on tehtävä, jotta maksutiedot siirtyvät Vardaan. eVaka lähettää Vardaan vain Lähetetty-tilassa olevien maksupäätösten tiedot. Ilman lähetettyjä maksupäätöksiä Vardaan ei siirry maksutietoja.

## Täysin maksuton varhaiskasvatus

### Maksuasetukset

Asetetaan Talous → Maksuasetukset:

- **Enimmäismaksu**: 0 €
- **Pienin perittävä**: 0 €
- Tulorajat voidaan asettaa mihin tahansa, koska enimmäismaksu on joka tapauksessa 0 €

Tällöin kaikille perheille generoituu automaattisesti 0 €:n maksupäätösluonnoksia, jotka taloushenkilöstö hyväksyy ja lähettää normaalisti. Vardaan siirtyy maksutieto 0 €:n asiakasmaksulla.

### Tulotiedot ja muistutukset

Kun maksu on aina 0 €, tulotietojen toimittaminen on tarpeetonta. Tulotietomuistutukset voi estää kirjaamalla perheille tulotiedoksi **"Korkein maksuluokka hyväksytty"** ilman päättymispäivää. Tällöin muistutusehtoa "tulotiedoissa on päättymispäivä enintään kuukauden päässä" ei täytetä eikä muistutuksia lähetetä.

## Osittain maksuton varhaiskasvatus

Kun vain osalla perheistä tai lapsista on maksuton varhaiskasvatus, maksuasetukset määritetään normaalisti tulorajoilla. Yksittäisten lasten maksut nollataan maksumuutoksilla tai päätöstyypin kautta.

### Maksumuutosten käyttö

Maksuttomille lapsille kirjataan lapsen tietoihin **maksumuutos** (tyyppi: vapautus) halutulle ajanjaksolle. Tämä nollaa kyseisen lapsen maksun, mutta muiden lasten ja perheiden maksut lasketaan normaalisti tulotietojen perusteella.

Maksumuutos voidaan kirjata lapsikohtaisesti Lapsen sivu → Talous → Maksumuutokset.

### Päätöstyypin käyttö

Vaihtoehtoisesti maksupäätöksen tyypiksi voidaan asettaa luonnosvaiheessa:

- **Huojennushakemus hyväksytty** — kokonainen vapautus maksuista
- **Huojennushakemus hyväksytty osittain** — osittainen vapautus

### Tulotiedot ja muistutukset

Tulotietomuistutukset lähetetään normaalisti perheille joilta peritään maksua. Vapautetuille perheille voidaan kirjata "Korkein maksuluokka hyväksytty" ilman päättymispäivää muistutusten estämiseksi.

## Yhteenveto

| Tilanne | Maksuasetukset | Tulotiedot | Muistutukset |
|---------|---------------|------------|-------------|
| Täysin maksuton | Enimmäismaksu 0 € | "Korkein maksuluokka hyväksytty" ilman päättymispäivää | Eivät lähde |
| Osittain maksuton | Normaalit tulorajat, vapautetuille lapsille maksumuutos (vapautus) | Normaalisti maksullisilta, vapautetuille "Korkein maksuluokka hyväksytty" | Lähtevät vain maksullisille |
