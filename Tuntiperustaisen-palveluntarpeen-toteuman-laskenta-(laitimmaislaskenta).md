# Sovelluskohde
Kunnissa joissa varhaiskasvatuksen käytetään tuntipohjaista palveluntarvetta lasketaan käytetyn palvelun määrä ns. laitimmaislaskennalla.

Laitimmaislaskennassa kullekkin päivälle lasketaan käytetty palveluntarve aika minuutin tarkkuudella. Pohjan käytetylle palveluntarpeelle muodostavat päivälle tehtyn läsnäolovarauksen alku- ja loppuajat. Tämän jälkee tarkastellaan henkilökunnan merkitsemiä läsnäolokirjausten alku- ja loppuaikoja jotka voivat suurentaa käytettyä palveluntarvetta.

## Esimerkki varhaiskasvatuksessa
<img width="558" alt="image" src="https://github.com/espoon-voltti/evaka/assets/886091/47dd1a6a-a083-442e-a29f-2e39ef6f0040">

Päivälle on tehty läsnäolovaraus 08.00-16.00. Lapsi on kirjattu saapuneeksi klo 09.10 ja lähteneeksi 5 minuuttia myöhemmin kuin varauksen loppu. Käytetyksi palveluntarpeeksi lasketaan 8 tuntia 5 minuuttia (08.00-16.10). Laskennassa käytetään siis laitimmaisia aikoja.

# Erikoistapaukset

## Esiopetus / valmistava opetus + täydentävä varhaiskasvatus
eVakaan määritellään yksikön tietoihin opetuksen alku- ja loppuaika. Tämä ajanjakso poistetaan käytetystä palveluntarpeesta.

## 5-vuotiaiden maksuton + täydentävä varhaiskasvatus
Laitimmaislaskennan loppusummasta vähennetään 4 tuntia.

## Loma-ajat
Mikäli halutaan, että loma-ajalla koko aika on maksullista, lapselle on tehtävä uusi "vain varhaiskasvatus"-tyyppinen sijoitus loma-ajaksi.

## Poisaolot
Avoimelle ajalle: Varaus poistuu -> Käytetty palveluntarve 0

Lukitulle ajalle: varaus säilyy -> Käytetty palveluntarve määräytyy varauksen pituuden mukaan

### Ei varausta + poissaolo
Käytetty palveluntarve määräytyy palveluntarpeen mukaan: kuukauden palveluntarve / 21