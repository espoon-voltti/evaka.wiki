# Yleiskuvaus

Työaikaintegraatio on toteutettu kaksisuuntaisen integraation tarjoavana rajapintana, johon Titania järjestelmä tuo työaikasuunnitelmia ja hakee toteumia. Tietojen tuonti ja haku tehdään yksikkö kerrallaan.

## Työaikakirjaukset

Henkilökunnan työvuorosuunnitelmat siirretään eVakasta Titaniaan manuaalisesti työvuorosuunnittelijan toimesta. Työvuorosuunnitelmat näkyvät eVakan selaimessa henkilökunta-sivulla henkilön ylärivillä. Työvuorosuunnitelmaa ei voi muokata eVakassa. Työntekijän kirjautuessa ryhmään, eVaka aloittaa luomaan työtoteumaa. Mikäli sisään- tai uloskirjautumisessa on yli 5 minuutin poikkeama, eVaka kysyy syykoodia poikkemalle. Kunnilla voi olla erilaisia käytänteitä liittyen itse Titanian käyttöön.

Syykoodit ovat seuraavat:

- Läsnä - lasketaan käyttöasteeseen
- Ylityö - lasketaan käyttöasteeseen
- Perusteltu muutos - lasketaan käyttöasteeseen
- Työasia - ei lasketa käyttöasteeseen, mutta kerryttää työaikaa
- Koulutus - ei lasketa käyttöasteeseen, mutta kerryttää työaikaa

Työaikaleimaukset haetaan eVakasta Titaniaan manuaalisesti Titanian toiminnanohjausliittymästä.

## Virheraportti

Titaniasta tuotu työvuorosuunnitelma tarkistetaan ristiriitojen varalta. Jos ristiriitoja löytyy, ne tallennetaan virheraporttiin, eikä työvuorosuunnitelmia tallenneta. Virheraportilla näytetään jokainen työvuorosuunnitelmien tuontiyritys ja siihen liittyvät ristiriidat.

![Screenshot 2024-12-16 at 13 54 49](https://github.com/user-attachments/assets/8b3db1c5-6981-4e16-82c6-cc401ed5256f)

Virheraportin rivit tyhjennetään ajastettuna ajona 30 päivää tuonnin jälkeen. Lisäksi yksittäinen rivi voidaan poistaa suoraan raportilta.