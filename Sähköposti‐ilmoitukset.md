## Sähköposti-ilmoitukset eVakassa

Järjestelmä lähettää sähköposti-ilmoituksia erilaisista toiminnoista. Korkealla tasolla viestit voi jaotella dynaamisesti ja ajastetusti lähetettäviin, sekä vastaanottajatyypin mukaan (kuntalainen tai työntekijä). Dynaamiset, toimintojen yhteydessä muodostetut ilmoitukset asetetaan lähetettäväksi mahdollisimman pian. Ajastetut viestit ovat esimerkiksi muistutuksia tulevista tapahtumista. Sähköposteja on myös luokiteltu tyypin mukaan, [selitykset alempana](#sähköpostityyppien-selitykset). Kuntalainen voi [Omat tiedot -sivulla](Huoltajan-toiminnot-vahvan-tunnistautumisen-takana#omat-tiedot) muokata [ilmoitusasetuksia](#ilmoitusasetukset-kuntalaisen-omat-tiedot--sivulla), ja valita millaisista toiminnoista haluaa vastaanottaa sähköposti-ilmoituksia.

### Vastaanottajamalli (kuntalainen vs. työntekijä)

- Kuntalaisille lähtevät viestit lähetetään `Email.create`-kutsulla ja luokitellaan `EmailMessageType`-tyypillä. Näihin sovelletaan vastaanottajan [ilmoitusasetuksia](#ilmoitusasetukset-kuntalaisen-omat-tiedot--sivulla) (poikkeus: `TRANSACTIONAL` lähetetään aina).
- Työntekijöille lähtevät viestit lähetetään `Email.createForEmployee`-kutsulla ilman `EmailMessageType`-luokitusta; ne ovat operatiivisia varoituksia.
- Osoitekohtaiset transaktionaaliset viestit (esim. vahvistuskoodi, ilmoitus vanhaan sähköpostiin) lähetetään `Email.createForAddress`-kutsulla, myös ilman tyyppiluokitusta.

#### Toimintojen yhteydessä lähetettävät viestit kuntalaisille

| Toiminto | Tekninen nimi | Sähköpostityyppi |
|---|---|---|
| Poissaolohakemus on hyväksytty tai hylätty | `SendAbsenceApplicationDecidedEmail` | `DECISION_NOTIFICATION` |
| _Varhaiskasvatuksen tukipäätös tehty_ | `SendAssistanceNeedDecisionEmail` | `DECISION_NOTIFICATION` |
| _Esiopetuksen tukipäätös tehty_ | `SendAssistanceNeedPreschoolDecisionEmail` | `DECISION_NOTIFICATION` |
| Uusi päätös tehty | `SendNewDecisionEmail` | `DECISION_NOTIFICATION` |
| Uusi maksupäätös tehty | `SendNewFeeDecisionEmail` | `DECISION_NOTIFICATION` |
| Uusi palvelusetelipäätös tehty | `SendNewVoucherValueDecisionEmail` | `DECISION_NOTIFICATION` |
| Ilmoitus palvelutarpeen hakemuksen päätöksestä | `SendServiceApplicationDecidedEmail` | `DECISION_NOTIFICATION` |
| Vahvistus keskusteluajan varauksesta | `SendDiscussionSurveyReservationEmail` | `DISCUSSION_TIME_NOTIFICATION` |
| Ilmoitus keskusteluajan peruutuksesta | `SendDiscussionSurveyReservationCancellationEmail` | `DISCUSSION_TIME_NOTIFICATION` |
| Ilmoitus uudesta asiakirjasta/dokumentista (esim. VASU, pedagoginen dokumentti) | `SendChildDocumentNotificationEmail` | `DOCUMENT_NOTIFICATION` |
| Ilmoitus uudesta pedagogisesta dokumentista | `SendPedagogicalDocumentNotificationEmail` | `INFORMAL_DOCUMENT_NOTIFICATION` |
| Ilmoitus uudesta viestistä | `SendMessageNotificationEmail` | `MESSAGE_NOTIFICATION` / `BULLETIN_NOTIFICATION`* |
| Hakemus lähetetty (varhaiskasvatus, kerho, esiopetus) | `SendApplicationEmail` | `TRANSACTIONAL` |
| Ilmoitus uudella selaimella kirjautumisesta | `SendNewBrowserLoginEmail` | `TRANSACTIONAL` |
| Ilmoitus salasanan muutoksesta | `SendPasswordChangedEmail` | `TRANSACTIONAL` |
| Sähköpostiosoitteen vahvistuskoodi | `SendConfirmationCodeEmail` | — |
| Ilmoitus sähköpostiosoitteen muutoksesta (vanhaan osoitteeseen) | `SendEmailChangedEmail` | — |

\* Viestiketjun tyypistä ja lähettäjästä riippuen: kunnallisen tilin lähettämä tiedote on `BULLETIN_NOTIFICATION`, muut viestit `MESSAGE_NOTIFICATION`.

#### Ajastetut viestit kuntalaisille (lähde: ```ScheduledJobs```)

| Toiminto | Ajastus | Tekninen nimi | Sähköpostityyppi |
|---|---|---|---|
| Muistutus puuttuvista lomavarauksista | Päivittäin klo 17:00 (2 päivää ennen varausajan sulkeutumista) | `SendMissingHolidayReservationsReminder` | `ATTENDANCE_RESERVATION_NOTIFICATION` |
| Muistutus puuttuvista läsnäolovarauksista | Sunnuntaisin klo 18:00 - tarkasteltava puuttuva jakso riippuu asetuksesta `featureConfig.citizenReservationThresholdHours`, jonka perusteella haetaan seuraava varattavissa oleva maanantai. Perusasetuksella `150` tämä tarkoittaa "viikon kuluttua alkavaa seuraavaa viikkoa" | `SendMissingReservationsReminder` | `ATTENDANCE_RESERVATION_NOTIFICATION` |
| Kalenteritapahtumien yhteenveto | Päivittäin klo 18:00 | `SendCalendarEventDigestEmail` | `CALENDAR_EVENT_NOTIFICATION` |
| Muistutus odottavista päätöksistä | Yöllä (nightly) Muistutus lähetetään päätöksestä, joka on lähetetty yli viikko sitten, mutta alle kaksi kuukautta sitten. Yksi päätös voi saada enintään kaksi muistutusmailia, ja näiden välillä on vähintään viikko | `SendPendingDecisionEmail` | `DECISION_NOTIFICATION` |
| Muistutus keskusteluajasta | Päivittäin klo 19:00 (2 päivää ennen tapahtumaa) | `SendDiscussionReservationReminderEmail` | `DISCUSSION_TIME_NOTIFICATION` |
| Ilmoitus uudesta keskustelukyselystä | Päivittäin klo 18:00 | `SendDiscussionSurveyCreationNotificationEmail` | `DISCUSSION_TIME_NOTIFICATION` |
| Muistutus uusille asiakkaille tulotietojen toimittamisesta | Päivittäin klo 6:45 | `SendNewCustomerIncomeNotificationEmail` | `INCOME_NOTIFICATION` |
| Muistutus vanhenevista tulotiedoista | Päivittäin klo 6:45 | `SendOutdatedIncomeNotificationEmail` | `INCOME_NOTIFICATION` |

#### Ajastetut viestit työntekijöille

| Toiminto | Ajastus | Tekninen nimi |
|---|---|---|
| Varoitus Nekku-asiakasnumeron poistosta | Päivittäin (ma–su) klo 7–17, 10 min välein | `SendNekkuCustomerNumberNullificationWarningEmail` |
| Varoitus epäonnistuneesta Nekku-tilauksesta | Perjantaisin klo 3:00 | `SendNekkuOrderFailureWarningEmail` |
| Varoitus erityisruokavalion poistosta Nekkussa | Päivittäin (ma–su) klo 7–17, 10 min välein | `SendNekkuSpecialDietRemovalWarningEmail` |
| Varoitus erityisruokavalion poistosta Jamixissa | Päivittäin (ma–su) klo 7–17, 10 min välein | `SendSpecialDietNullificationWarningEmail` |

### Sähköpostityyppien selitykset

| Sähköpostityyppi | Tarkoitus |
|---|---|
| `TRANSACTIONAL` | Viestit, jotka lähetetään käyttäjän oman toiminnon seurauksena (esim. “hakemus vastaanotettu”); lähetetään aina vastaanottajalle. |
| `MESSAGE_NOTIFICATION` | Ilmoitukset uusista eVaka-viesteistä varhaiskasvatuksen henkilöstöltä, mukaan lukien yksikönjohtajan lähettämät tiedotteet. |
| `BULLETIN_NOTIFICATION` | Ilmoitukset kunnallisten tilien (kaupungin) yleisistä tiedotteista. |
| `INCOME_NOTIFICATION` | Tulotietoihin liittyvät ilmoitukset, kuten muistutukset vanhentuvista tai puuttuvista tulotiedoista. |
| `CALENDAR_EVENT_NOTIFICATION` | Ilmoitukset päiväkotiryhmien uusista kalenteritapahtumista. |
| `DECISION_NOTIFICATION` | Ilmoitukset uusista päätöksistä (esim. varhaiskasvatuspäätös, tuen päätös, talouspäätökset). |
| `DOCUMENT_NOTIFICATION` | Ilmoitukset virallisista asiakirjoista, jotka eivät ole päätöksiä (esim. VASU, pedagogiset arviot). |
| `INFORMAL_DOCUMENT_NOTIFICATION` | Ilmoitukset epävirallisista dokumenteista (esim. lasten piirrosten valokuvat). |
| `ATTENDANCE_RESERVATION_NOTIFICATION` | Muistutukset läsnäolovarauksien tekemisestä. |
| `DISCUSSION_TIME_NOTIFICATION` | Keskusteluajan (vanhempien–henkilöstön tapaamiset) liittyvät ilmoitukset. |

Huom: `TRANSACTIONAL` on aina käytössä (ohitettava ilmoitusasetuksista), ks. `EmailMessageType.alwaysEnabled`.

### Ilmoitusasetukset kuntalaisen Omat tiedot -sivulla
<img width="1344" height="707" alt="Ilmoitusasetukset Omat tiedot -sivulla" src="https://github.com/user-attachments/assets/b974eabe-25fc-4328-a5ee-fe2a83d96d47" />
