eVaka käyttää kahta eri VTJ-rajapintaa: henkilön kaikki tiedot haetaan [VTJKysely-palvelusta](https://dvv.fi/vtjkysely-rajapinta), ja tiedot muutoksista saadaan [VTJ Muutostietopalvelusta](https://dvv.fi/vtj-muutosrajapinta).

## VTJKysely-integraatio

Henkilöllä voi olla VTJ henkilötiedoissa monta osoitetta. Evaka valitsee käytettävän osoitteen seuraavassa järjestyksessä:
1. Kotimainen postiosoite TAI
2. Ensimmäinen tilapäinen kotimainen lähiosoite TAI
3. Vakinainen kotimainen lähiosoite


## MUTPa-integraatio

MUTPan kautta tulee tieto siitä että jonkin eVakassa olevan henkilön VTJ-tiedot ovat muuttuneet. Evaka hakee herätteen saatuaan muuttuneet tiedot VTJKysely-integraation kautta.