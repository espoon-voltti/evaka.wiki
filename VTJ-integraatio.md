eVaka käyttää kahta eri VTJ-rajapintaa: henkilön kaikki tiedot haetaan [VTJKysely-palvelusta](https://dvv.fi/vtjkysely-rajapinta), ja tiedot muutoksista saadaan [VTJ Muutostietopalvelusta](https://dvv.fi/vtj-muutosrajapinta).

## VTJKysely-integraatio

Henkilöllä voi olla VTJ henkilötiedoissa monta osoitetta. Evaka valitsee käytettävän osoitteen seuraavassa järjestyksessä:
1. Kotimainen postiosoite TAI
2. Ensimmäinen tilapäinen kotimainen lähiosoite TAI
3. Vakinainen kotimainen lähiosoite


## VTJ Muutostietopalvelusta-integraatio

VTJ Muutostietopalvelusta eli MUTPasta tulee tieto siitä että eVakassa olevan henkilön VTJ-tiedot ovat muuttuneet. Tämän herätteen saatuaan eVaka hakee henkilön viimeisimmät tiedot VTJKysely-integraation kautta.