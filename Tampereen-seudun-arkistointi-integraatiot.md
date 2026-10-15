# Tampereen seudun arkistointi-integraatiot

Tampereen seudulla eVakasta on käytössä kaksi arkistointi-integraatiota:

| Kunta                      | Liitäntä                                      | Kuittaus vastaanotosta                                              |
| -------------------------- | ----------------------------------------------- | ------------------------------------------------------------------- |
| Tampere                    | REST-rajapinta Frends-integraatioalustan kautta | kyllä: arkisto palauttaa tunnisteen tai virheen samassa kutsussa   |
| Nokia, Pirkkala, Kangasala | SFTP-tiedostosiirto Twebiin                     | ei: eVaka tietää vain, että tiedostot kirjoitettiin palvelimelle |

Kummassakin liitännässä on sama ajastus- ja poimintalogiikka, ja kumpikin vie samat asiakirjaryhmät. Metatiedot muodostetaan Profiumin SÄHKE2-pohjaisen vastaanottoskeeman mukaisesti, mutta kenttien sisällössä on eroja.

Tekniset kuvaukset, esimerkkiviestit ja skeemaviittaukset ovat eVakan repossa:

- [Tampere (Frends, REST)](https://github.com/espoon-voltti/evaka/tree/master/docs/archival/tampere-frends-rest)
- [Nokia, Pirkkala ja Kangasala (Tweb, SFTP)](https://github.com/espoon-voltti/evaka/tree/master/docs/archival/tweb-sftp)

## Arkistoitavat asiakirjat

- Varhaiskasvatus- ja esiopetuspäätökset sekä täydentävän varhaiskasvatuksen päätökset (hyväksytyt ja hylätyt)
- Maksu- ja arvopäätökset (lähetetyt ja mitätöidyt)
- Lomakepohjista tehdyt lapsen asiakirjat, joiden pohjassa on valittu ulkoinen arkistointi: suunnitelmat ja arviot (valmiit) sekä päätösasiakirjat (hyväksytyt, hylätyt ja mitätöidyt)

Kerhopäätökset eivät kuulu ajastettuun vientiin.

Päätösten sekä maksu- ja arvopäätösten tehtäväluokat ja säilytysajat ovat kuntakohtaisessa konfiguraatiossa (`archiveMetadataConfigs`). Lomakepohjiin perustuvissa asiakirjoissa tehtäväluokka ja säilytysaka määritellään asiakirjapohjaan.

## Milloin asiakirjat viedään

Ajastettu ajo valitsee joka ilta enintään päivärajan verran asiakirjoja, ja kiintiö jaetaan asiakirjaryhmien kesken niiden määrien suhteessa. Oletusviiveet:

| Asiakirja                                 | Ehdolle                                                    |
| ----------------------------------------- | ---------------------------------------------------------- |
| Varhaiskasvatus- ja esiopetuspäätökset | 180 pv päätöksen ratkaisusta                            |
| Maksu- ja arvopäätökset                | 180 pv hyväksymisestä                                    |
| Suunnitelmat ja muut lapsen asiakirjat    | 180 pv asiakirjapohjan voimassaolon päättymisestä       |
| Lapsen päätösasiakirjat                | 30 pv siitä, kun lapsen viimeinen sijoitus on päättynyt |

Viiveet ja päiväraja ovat kuntakohtaisia asetuksia. Pääkäyttäjä voi lisäksi viedä yksittäisen asiakirjan käsin.

Asiakirjaa, joka on kerran merkitty arkistoiduksi, ei viedä uudelleen ajastetusti. Jos jo arkistoitu maksu- tai arvopäätös mitätöidään myöhemmin, arkistoon jää tila "Lähetetty". Ajastettu ajo ei vie lainkaan lapsen asiakirjoja, joiden pohjan voimassaololla ei ole päättymispäivää.

## Virhetilanteet

Jos vienti epäonnistuu, asiakirjaa ei merkitä arkistoiduksi, ja se tulee uudelleen ehdolle seuraavana päivänä. Virheet näkyvät eVakan lokeissa.

Tampereen REST-liitännässä virhe havaitaan myös silloin, kun arkisto hylkää asiakirjan, sillä Frends palauttaa arkiston vastauksen eVakalle samassa kutsussa HTTP-virhekoodina. Tweb-liitännässä eVaka havaitsee vain tiedostosiirron virheet. Arkistossa tapahtuvat virheet, esimerkiksi metatietojen hylkääminen, eivät näy eVakassa, joten vientien onnistuminen pitää tarvittaessa täsmäyttää arkiston kanssa.

Uusiin integraatioihin suositellaan kuittaavaa rajapintaa, ks. [Uuden kunnan arkistointi-integraatio](Uuden-kunnan-arkistointi-integraatio).
