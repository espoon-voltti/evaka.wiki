# Tampereen seudun tiedonsiirto perusopetukseen

Tampereen eVakassa (trevaka) on automatisoitu tiedonsiirto esiopetuksesta perusopetukseen. Tiedonsiirto toteutetaan lomakepohjaeditorilla luodulla asiakirjalla. Valmiit asiakirjat viedään ajastetussa ajossa JSON-muodossa S3-tallennustilaan.

## Toimintaperiaate

Tiedonsiirto hyödyntää eVakan yleistä lomakepohjainfrastruktuuria (ks. [[Lomakepohjat ja lapsen asiakirjat]]). Lomakkeen tyyppi on `Muu lomake` (`OTHER`). Tampereen kuntakohtainen erityistoiminnallisuus on ajastettu vientiajo, joka tunnistaa oikeat asiakirjat ja muodostaa niistä JSON-viennin S3-tallennustilaan.

## Työnkulku

1. **Pääkäyttäjä luo lomakepohjan** lomakepohjaeditorilla. Pohjan nimeen tulee sisältyä teksti "tiedonsiirto esiopetuksesta perusopetukseen". Voimassaoloajaksi asetetaan tyypillisesti lukukausi, ja lomake otetaan käyttöön esiopetuksen sijoituksilla.
2. **Pääkäyttäjä julkaisee pohjan.** Julkaistua pohjaa ei voi enää muokata sisällön osalta.
3. **Henkilökunta avaa asiakirjan lapsille** Lapsen asiakirjat -välilehdeltä tai ryhmänäkymästä. Jokaiselle lapselle syntyy oma asiakirja.
4. **Henkilökunta täyttää asiakirjan** ja merkitsee sen valmiiksi (Luonnos &rarr; Valmis).
5. **Ajastettu vienti** poimii valmiit asiakirjat ja vie ne JSON-muodossa S3:een.

## Ajastettu vienti

Vientiajo (`ExportPreschoolChildDocuments`) ajetaan oletuksena **1. elokuuta**. Se on oletuksena pois päältä ja aktivoidaan Tampereen ympäristöasetuksissa.

### Oikean lomakepohjan tunnistaminen

Vientiajo etsii lomakepohjan nimen perusteella:

```sql
SELECT id FROM document_template
WHERE name ILIKE '%tiedonsiirto esiopetuksesta perusopetukseen%'
  AND upper(validity) <= {vientipäivä}
  AND published
ORDER BY validity DESC
LIMIT 1
```

Ehdot:
* Pohjan nimessä on teksti "tiedonsiirto esiopetuksesta perusopetukseen" (kirjainkoosta riippumaton)
* Pohjan voimassaolo on päättynyt ennen vientihetkeä (eli edellisen lukuvuoden pohja)
* Pohja on julkaistu
* Jos ehdot täyttäviä pohjia on useita, valitaan uusin

### Asiakirjojen poiminta

Löydetyn pohjan perusteella haetaan valmiit asiakirjat:

```sql
SELECT DISTINCT ON (cd.child_id) cd.child_id, v.published_content
FROM child_document cd
LEFT JOIN child_document_latest_published_version v ON v.child_document_id = cd.id
WHERE cd.template_id = {templateId}
  AND cd.status = 'COMPLETED'
ORDER BY cd.child_id, v.published_at DESC NULLS LAST
```

Ehdot:
* Asiakirja on sidottu tunnistettuun lomakepohjaan (`template_id`)
* Asiakirja on Valmis-tilassa (`COMPLETED`)
* Jokaiselta lapselta poimitaan vain yksi asiakirja (viimeksi julkaistu)

### Viennin JSON-skeema

JSON-tiedosto viedään S3:een polkuun `reporting/preschool/{kuntakoodi}_evaka_child_documents_{pvm}.json` (esim. `837_evaka_child_documents_2025-08-01.json`). Kuntakoodi tulee ympäristöasetuksesta `ophEnv.municipalityCode`.

Tiedoston juurielementti on taulukko, jossa kukin alkio vastaa yhtä lasta:

```json
[
  {
    "child": {
      "oid": "1.2.246.562.24.xxxxx",
      "date_of_birth": "1980-01-01",
      "first_name": "Etunimi",
      "last_name": "Sukunimi"
    },
    "document": {
      "Kysymyksen otsikko": "vastaus"
    }
  }
]
```

#### `child`-objekti

| Kenttä | Tyyppi | Kuvaus |
|--------|--------|--------|
| `oid` | `string \| null` | Lapsen OPH-henkilö-OID (`person.oph_person_oid`). Voi olla `null`, jos OID:ia ei ole asetettu. |
| `date_of_birth` | `string` | Syntymäaika muodossa `VVVV-KK-PP` |
| `first_name` | `string` | Etunimi |
| `last_name` | `string` | Sukunimi |

#### `document`-objekti

Avaimet ovat lomakepohjan kysymysten `label`-kenttiä. Arvon tyyppi riippuu kysymystyypistä. `STATIC_TEXT_DISPLAY`-tyyppiset kysymykset suodatetaan pois viennistä.

| Kysymystyyppi | JSON-arvo | Esimerkki |
|---------------|-----------|-----------|
| `TEXT` | `string` | `"vastaus"` |
| `CHECKBOX` | `boolean` | `true` |
| `CHECKBOX_GROUP` | `string[]` — valittujen vaihtoehtojen label-tekstit | `["valinta 1", "valinta 2"]` |
| `RADIO_BUTTON_GROUP` | `string \| null` — valitun vaihtoehdon label-teksti | `"vaihtoehto A"` |
| `DATE` | `string \| null` — päivämäärä muodossa `PP.KK.VVVV` | `"02.01.2025"` |
| `GROUPED_TEXT_FIELDS` | `object[]` — taulukko, jossa kukin rivi on objekti sarakkeiden label-arvo-pareista | ks. alla |

`GROUPED_TEXT_FIELDS`-esimerkki (esim. taulukko, jossa sarakkeet "sarake 1", "sarake 2", "sarake 3"):

```json
[
  {"sarake 1": "rivi 1 arvo 1", "sarake 2": "rivi 1 arvo 2", "sarake 3": "rivi 1 arvo 3"},
  {"sarake 1": "rivi 2 arvo 1", "sarake 2": "rivi 2 arvo 2", "sarake 3": "rivi 2 arvo 3"}
]
```

Huomioitavaa:
* `CHECKBOX_GROUP` ja `RADIO_BUTTON_GROUP` -tyypeissä vientiin tulee vaihtoehdon **näyttöteksti** (label), ei sisäinen tunniste (id)
* `DATE`-tyypissä päivämäärämuoto poikkeaa `child.date_of_birth`-kentästä (`PP.KK.VVVV` vs. `VVVV-KK-PP`)

## Toteutuksen sijainti

| Osa | Repo | Polku |
|-----|------|-------|
| Lomakepohjaeditori ja asiakirjojen hallinta | evaka | `service/.../document/` ja `frontend/.../document-templates/` |
| Vientiajo ja JSON-muodostus | trevaka | `service/.../trevaka/export/ExportPreschoolChildDocumentsService.kt` |
| Ajastetun ajon konfiguraatio | trevaka | `service/.../fi/tampere/trevaka/TampereScheduledJobs.kt` |
